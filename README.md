# secure-devcontainer

A hardened [Dev Container](https://containers.dev) template for running
[Claude Code](https://claude.com/claude-code) (or any AI coding agent) in
no-permissions / auto-accept mode with a meaningfully reduced blast radius if
the agent goes off the rails.

## Security model

| Control | Mechanism | Where |
| --- | --- | --- |
| Non-root agent user | Runs as `node` (uid 1000), no sudo | `devcontainer.json` `remoteUser` |
| No privilege escalation | `no-new-privileges:true` | `docker-compose.yml` `security_opt` |
| No Linux capabilities | `cap_drop: [ALL]` — agent inherits none | `docker-compose.yml` |
| Bounded filesystem | Only the host project is mounted; sibling repos and parent-dir secrets are not visible | `volumes: ..:/workspaces:cached` |
| Egress allowlist | iptables + ipset default-deny; programmed by root at PID 1, then NET_ADMIN is gone from the agent's user namespace | `init-firewall.sh` |
| Pinned CLI | `DISABLE_AUTOUPDATER=1` so Claude Code can't silently self-update inside the sandbox | `Dockerfile` |
| Persistent Claude login | Named volume `claude-config` survives rebuilds | `docker-compose.yml` |
| Baked-in tooling | Claude Code, `gh`, Bun, OpenSSH client installed at build time as root — on PATH whether launched via VS Code or raw `docker compose` | `Dockerfile` |
| Headless GitHub auth | `gh` reads `GH_TOKEN` from env (no browser flow); optional repo-scoped deploy key for `git push` | `.env` / `docker-compose.yml` |

The firewall runs once at container start as root (PID 1, which holds
`NET_ADMIN`) and then idles. The agent runs as `node`, which has neither
`NET_ADMIN` nor sudo, so it cannot tear the rules down. VS Code attaches over
Docker's exec channel, not over the network, so a locked-down firewall never
prevents attaching.

## How it fits together

```mermaid
flowchart LR
  subgraph host["Host (Mac)"]
    vscode["VS Code<br/>Reopen in Container"]
    proj[("project dir<br/>(only this is mounted)")]
  end

  subgraph ctr["Dev container"]
    pid1["PID 1 (root)<br/>init-firewall.sh → sleep"]
    agent["node user (non-root, no sudo)<br/>Claude Code · gh · bun · project tools"]
    vol[("claude-config volume<br/>login survives rebuilds")]
  end

  vscode -- "docker exec<br/>(not affected by firewall)" --> agent
  proj -- "bind mount<br/>/workspaces/&lt;project&gt;" --> agent
  vol --- agent
  pid1 -. "programs iptables + ipset<br/>(NET_ADMIN only here)" .-> fw{"Egress firewall<br/>default deny"}
  agent --> fw
  fw -- "allowlisted domains / IPs" --> allowed["Anthropic API, GitHub,<br/>npm, your project's hosts"]
  fw -. "everything else" .-x blocked["blocked"]
```

The container drops all Linux capabilities for the agent (`cap_drop: ALL`,
`no-new-privileges`); only the root firewall setup at startup holds
`NET_ADMIN`/`NET_RAW`. Inbound to a local dev server and VS Code's exec channel
are unaffected; outbound is limited to `ALLOWED_DOMAINS` /
`ALLOWED_DOMAINS_WIDE` / `ALLOWED_IPS` in `init-firewall.sh`.

## Use as a template

```sh
# Create a new project from this template
gh repo create my-project --template dennisworks/secure-devcontainer --private --clone
cd my-project

# Open in VS Code and reopen in the dev container
code .
# Cmd+Shift+P → "Dev Containers: Reopen in Container"
```

Or copy the folder into an existing project:

```sh
cp -r /path/to/secure-devcontainer/.devcontainer ./
```

## Per-project customization

Most projects need to tweak a handful of things — every spot is commented in
the source files.

1. **Allowed egress** — `.devcontainer/init-firewall.sh`, `ALLOWED_DOMAINS`.
   The base set covers Claude + GitHub + npm. Uncomment / add entries for your
   language's package mirror (PyPI, crates.io, proxy.golang.org, …) and any
   API hosts your project calls. For endpoints reached by fixed IP (no DNS),
   add them to `ALLOWED_IPS`.
2. **Project dependencies** — `.devcontainer/devcontainer.json`,
   `postCreateCommand`. The tools (Claude Code, `gh`, Bun, ssh) are already in
   the image — set this to your stack's install step only, e.g. `"npm ci"` or
   `"pip install -r requirements.txt"`.
3. **Git identity + GitHub auth** — copy `.devcontainer/.env.example` →
   `.devcontainer/.env`, set `GIT_AUTHOR_NAME`/`GIT_AUTHOR_EMAIL` and
   `GH_TOKEN`, then uncomment `env_file: .env` in `docker-compose.yml`.
4. **Git push over SSH** *(optional)* — generate a repo-scoped deploy key
   (`ssh-keygen -t ed25519 -f ~/.ssh/agent-deploy-key -N ''`), add the `.pub`
   as a **write** deploy key on the repo (with `main` branch-protected), set
   `HOST_AGENT_KEY` in `.env`, and uncomment the deploy-key volume mount +
   the self-starting `command` block in `docker-compose.yml`.
5. **Auto-start dev server** — either the `postStartCommand` in
   `devcontainer.json` (VS Code path) or the commented self-starting `command`
   block in `docker-compose.yml` (raw `docker compose` path).
6. **Sibling services** — `.devcontainer/docker-compose.yml`. Add `postgres`,
   `mongo`, `redis`, etc. as additional services and reference them via
   `depends_on`. Sibling services on the compose network are reachable without
   adding them to the firewall allowlist (the Docker subnet is already
   allowed).
7. **Ports** — `.devcontainer/docker-compose.yml`, `ports:` block. Uncomment
   to expose your dev server to the host.

## Verifying the sandbox

After the container boots:

```sh
# Inside the dev container, as `node`
sudo -n true 2>&1                 # should: "sudo: a password is required" (no sudo)
id                                # uid=1000(node) gid=1000(node)
curl -m 3 https://example.com     # should: time out (not on allowlist)
curl -m 5 https://api.github.com  # should: 200 OK (on allowlist)
iptables -L 2>&1                  # should: "Permission denied" (no NET_ADMIN)

# Baked-in tooling on PATH
claude --version
gh --version
bun --version
ssh -V
```

## Notes

- `updateRemoteUserUID: false` skips the dev container startup uid remap (its
  chown can't run under `cap_drop: ALL`). On macOS Docker Desktop the file-
  sharing layer usually exposes bind-mount files as owned by the container's
  `node` user, so writes from the agent work fine. On Linux (and sometimes
  macOS under specific Docker Desktop settings), files appear at the host uid
  and `node` may hit EACCES on writes — see the next bullet.
- `init-firewall.sh` allowlists the IPs each domain resolves to **at startup**.
  CDN-backed hosts can rotate IPs; if a normally-allowed host starts failing,
  rebuild the container (or re-run the script as root) to re-resolve.
- Claude Code's auto-updater is disabled in the sandbox via
  `DISABLE_AUTOUPDATER=1` so the pinned version inside the container can't
  drift mid-session.

## Gotchas (and what to uncomment when you hit them)

All of these are documented inline in `.devcontainer/docker-compose.yml`; this
section is a map to find the right comment block.

- **`EACCES` on `npm install` / `pip install` writing into the workspace.**
  Your bind-mount uid mapping isn't showing files as `node`-owned. Two
  options:
  - Move write-heavy generated dirs (`node_modules`, `.next`, `.venv`,
    `target`) into named volumes — see the commented `workspaces-node-modules`
    example. Cleanest, and also avoids wrong-platform binaries from a host
    install contaminating the container. **The Dockerfile must `mkdir -p` each
    such path** so the volume initializes node-owned (already done for
    `node_modules`); a fresh named volume mounted at a path missing from the
    image inits root-owned and `npm ci` will `EACCES` — and `cap_drop: ALL`
    blocks fixing it at runtime.
  - For the `package.json` / lockfiles you must write through the bind mount,
    uncomment the `group_add: ["${HOST_GID:-20}"]` block and `chmod g+w` the
    affected files on the host.
- **`su: cannot set groups: Operation not permitted`** when you extend the
  entrypoint with `su node -c '...'` to drop privileges before launching a
  dev server (as the commented self-starting `command` block does). Uncomment
  the `- SETGID` / `- SETUID` lines in `cap_add` —
  those caps are needed for `su` to call `setgroups()`/`setuid()` even from
  root under `cap_drop: ALL`. They're held by PID 1 only and don't leak to
  the agent.
- **Sibling-project secrets leaking into the container.** Don't change
  `..:/workspaces:cached` to `../..:/workspaces` or similar — the whole
  point of the `..` mount is that it's exactly the workspace root. If you
  need files outside it, mount them in explicitly with `:ro`.

## License

MIT.
