# Secure Dev Container image for running Claude Code (or any AI coding agent)
# in no-permissions / auto-accept mode without exposing the host.
#
# Pairs with .devcontainer/docker-compose.yml, which:
#   - drops ALL Linux capabilities (adds NET_ADMIN/NET_RAW only for the
#     firewall init, which the non-root agent user cannot use anyway)
#   - sets no-new-privileges
#   - scopes the bind mount to ONLY the host project (no sibling repos)
#   - runs init-firewall.sh at startup to apply an egress allowlist
#
# Debian-based so Dev Container Features (git-lfs, github-cli, node, dot-config)
# install correctly — those Features ship bash install scripts targeting
# apt-based distros and fail on Alpine.
FROM node:22-bookworm-slim AS devcontainer

# Base tooling the Features and the egress firewall expect.
# openssl is a small, generically-useful dependency (many toolchains — e.g.
# Prisma's query engine — need it at runtime); safe to leave in.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        dnsutils \
        git \
        gnupg2 \
        iproute2 \
        iptables \
        ipset \
        openssl \
        wget \
    && rm -rf /var/lib/apt/lists/*

# Egress allowlist firewall, run as root at container start (see the `command`
# and cap_add in .devcontainer/docker-compose.yml). dnsutils/iptables/ipset above
# are what the script needs.
COPY init-firewall.sh /usr/local/bin/init-firewall.sh
RUN chmod +x /usr/local/bin/init-firewall.sh

# Pre-create the node user's config dir so the persisted `claude-config` volume
# (see docker-compose.yml) initializes owned by node — at runtime all caps are
# dropped, so a startup chown can't run. Pin the CLI (no self-update in the sandbox).
ENV DISABLE_AUTOUPDATER=1
RUN mkdir -p /home/node/.claude && chown -R node:node /home/node/.claude

# Install Claude Code at build time, as root. Doing it here (rather than in
# devcontainer.json's postCreateCommand) is deliberate: postCreateCommand runs as
# the non-root `node` user, which cannot write to the root-owned global prefix
# (/usr/local/lib/node_modules), so `npm install -g` there fails and the CLI never
# lands on PATH. Baking it into the image puts `claude` on PATH for all users and
# survives rebuilds — and, unlike devcontainer.json `features`/lifecycle hooks, it
# is present even when the container is launched via raw `docker compose`.
# Pinned on purpose: DISABLE_AUTOUPDATER stops in-container updates, and an
# unversioned install gets cached by Docker, so a rebuild keeps the old CLI.
# To update, change this version (`npm view @anthropic-ai/claude-code version`)
# and Rebuild the container; only this layer and those after it rebuild.
ARG CLAUDE_CODE_VERSION=2.1.336
RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}

# Install Bun. Required by some Claude Code plugins and by Bun-native projects.
# BUN_INSTALL=/usr/local puts the binary on PATH for the non-root `node` user with
# no shell-rc fiddling. `unzip` is what bun's installer uses to expand its tarball.
RUN apt-get update \
    && apt-get install -y --no-install-recommends unzip \
    && rm -rf /var/lib/apt/lists/* \
    && curl -fsSL https://bun.sh/install | BUN_INSTALL=/usr/local bash \
    && bun --version

# GitHub CLI — baked in here rather than delegated to the `github-cli` Dev
# Container Feature, because a container launched via raw `docker compose` ignores
# devcontainer.json `features`. Installed from GitHub's official apt repo so `gh`
# lands on PATH for all users and survives rebuilds. Auth is headless: `gh`
# auto-reads GH_TOKEN from the environment (inject it via the app service's
# `env_file: .env` — see docker-compose.yml), so no interactive `gh auth login`
# is needed — which matters because an agent here can't complete a browser flow.
RUN mkdir -p -m 755 /etc/apt/keyrings \
    && curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
        -o /etc/apt/keyrings/githubcli-archive-keyring.gpg \
    && chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
        > /etc/apt/sources.list.d/github-cli.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends gh \
    && rm -rf /var/lib/apt/lists/* \
    && gh --version

# OpenSSH client — so native `git push` works over an SSH remote
# (git@github.com:…). No private key is baked into the image. To enable pushes,
# mount a repo-scoped deploy key read-only and point git at it — see the
# commented deploy-key volume + `command` block in docker-compose.yml. The egress
# firewall already allows GitHub's SSH IP ranges and its ACCEPT rule isn't
# port-restricted, so port 22 to GitHub is reachable. `accept-new` auto-trusts
# GitHub's host key on first connect so non-interactive pushes don't block on a
# host-verification prompt.
RUN apt-get update \
    && apt-get install -y --no-install-recommends openssh-client \
    && rm -rf /var/lib/apt/lists/* \
    && mkdir -p /etc/ssh/ssh_config.d \
    && printf 'Host github.com\n    StrictHostKeyChecking accept-new\n' \
        > /etc/ssh/ssh_config.d/github.conf

WORKDIR /workspaces

# Pre-create the named-volume mount points under /workspaces and chown the tree
# to node. A fresh (empty) named volume initializes its ownership by copying the
# image's directory AT THE MOUNT PATH — so the path MUST exist in the image and
# be node-owned, or the volume inits root-owned and the non-root `node` user
# can't write into it (EACCES on first `npm ci` / `pip install`). `cap_drop: ALL`
# removes CHOWN, so this can't be fixed at runtime — it has to happen at build
# time. Every named volume you mount under /workspaces in docker-compose.yml
# needs a matching `mkdir -p` here. node_modules is pre-created for the commented
# example; add /workspaces/.next, /generated, /target, /.venv, … as you enable them.
RUN mkdir -p /workspaces/node_modules \
    && chown -R node:node /workspaces
