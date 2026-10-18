# Base

# Clean-install walkthrough

A step-by-step run of `h-network/base` from nothing to a working agent, with the
real terminal output at each step. Everything here is a recorded clean run — not
idealised output.

> **TL;DR** — `docker run -it --rm ghcr.io/h-network/base:latest` and you're in.
> The sections below build from source so you can see each piece land.

---

## 0. The host

This walkthrough runs on a stock h-network host — that's its login banner:

```text
  ██╗  ██╗      ███╗   ██╗███████╗████████╗██╗    ██╗ ██████╗ ██████╗ ██╗  ██╗
  ██║  ██║      ████╗  ██║██╔════╝╚══██╔══╝██║    ██║██╔═══██╗██╔══██╗██║ ██╔╝
  ███████║█████╗██╔██╗ ██║█████╗     ██║   ██║ █╗ ██║██║   ██║██████╔╝█████╔╝
  ██╔══██║╚════╝██║╚██╗██║██╔══╝     ██║   ██║███╗██║██║   ██║██╔══██╗██╔═██╗
  ██║  ██║      ██║ ╚████║███████╗   ██║   ╚███╔███╔╝╚██████╔╝██║  ██║██║  ██╗
  ╚═╝  ╚═╝      ╚═╝  ╚═══╝╚══════╝   ╚═╝    ╚══╝╚══╝ ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝

  H-VM // hb-l.nl // h-vm
```

Only Docker is required — the image carries its own toolchain:

```console
h-lab@h-vm:~$ docker --version
Docker version 29.7.2, build a7dcaa6
```

---

## 1. Start from a clean slate

So this is a true first run — no cached image, no leftover volumes shadowing the
seeded config (see [the volume note](#appendix-the-volume-gotcha)):

```console
h-lab@h-vm:~$ docker compose down -v 2>/dev/null; docker rmi ghcr.io/h-network/base:latest 2>/dev/null; echo "clean"
clean
```

---

## 2. Get the image

Two ways — both give the same image. This walkthrough **builds from source** so
every step is visible; to just use it, pull instead:

```bash
docker run -it --rm ghcr.io/h-network/base:latest     # pull & run, no clone
```

Building from source:

```console
h-lab@h-vm:~$ git clone https://github.com/h-network/base.git && cd base
Cloning into 'base'...
remote: Enumerating objects: 120, done.
remote: Total 120 (delta 58), reused 95 (delta 33), pack-reused 0 (from 0)
Receiving objects: 100% (120/120), 58.69 KiB | 3.09 MiB/s, done.
Resolving deltas: 100% (58/58), done.

h-lab@h-vm:~/base$ docker compose build
[+] Building 61.3s (20/20) FINISHED
 => [internal] load build definition from Dockerfile                             0.0s
 => [internal] load metadata for docker.io/library/ubuntu:24.04                  0.8s
 => CACHED [ 2/13] RUN apt-get update && apt-get install … perl … jq … tmux …    0.0s
 => CACHED [ 3/13] RUN … githubcli-archive-keyring … apt-get install … gh        0.0s
 => CACHED [ 4/13] RUN … sudoers.d/ubuntu … mkdir -p /workspace                  0.0s
 => [ 5/13] RUN cd /workspace && curl … h-agent/main/install.sh | … bash        21.9s
 => [ 6/13] COPY h-app/smoketest.sh /usr/local/bin/smokeTest                     0.0s
 => [ 8/13] COPY h-app/motd /usr/local/bin/h-motd                                0.0s
 => [ 9/13] RUN chmod 755 /usr/local/bin/h-motd && printf … >> /etc/bash.bashrc  0.2s
 => [11/13] COPY --chown=ubuntu:ubuntu h-app/tmux.conf /home/ubuntu/.tmux.conf   0.0s
 => [12/13] RUN smokeTest                                                        0.2s
 => exporting to image                                                          37.6s
 => => naming to ghcr.io/h-network/base:latest                                   0.0s
[+] build 1/1
 ✔ Image ghcr.io/h-network/base:latest Built
```

> **Step `[ 5/13]` is the whole agent layer.** base hands off to h-agent's
> installer — the CLIs, helpers and seeded config all land in that one step
> (21.9 s here). Everything after it is base's own files (`smokeTest`, the MOTD,
> tmux). `[12/13] RUN smokeTest` passing means the finished image was verified
> before it was tagged.

---

## 3. First shell — the banner

The moment the shell opens, the login banner prints:

```console
h-lab@h-vm:~/base$ docker compose run --rm dev
Container base-dev-run-93cf3424d4dc  Created
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.


  ██████╗  █████╗ ███████╗███████╗
  ██╔══██╗██╔══██╗██╔════╝██╔════╝
  ██████╔╝███████║███████╗█████╗
  ██╔══██╗██╔══██║╚════██║██╔══╝
  ██████╔╝██║  ██║███████║███████╗
  ╚═════╝ ╚═╝  ╚═╝╚══════╝╚══════╝

  h-network/base // general-purpose dev container for the agent CLIs

  Agents     claude · codex · agy
  Helpers    seedProfile · setupConfigDir · h-agent-capture
  Start      h-agent
  Workspace  /workspace
  Docs       github.com/h-network/base

ubuntu@h-dev:/workspace$
```

> In a real terminal the wordmark is green and the tagline cyan (truecolor);
> copy-paste flattens the colour. The banner shows once per interactive session —
> it never prints into an agent's output or a piped command.

---

## 4. Verify the toolchain

Everything the image promises is on `PATH` — all under `~/.local/bin`, where
h-agent's installer placed it:

```console
ubuntu@h-dev:/workspace$ command -v claude codex agy h-agent seedProfile setupConfigDir
/home/ubuntu/.local/bin/claude
/home/ubuntu/.local/bin/codex
/home/ubuntu/.local/bin/agy
/home/ubuntu/.local/bin/h-agent
/home/ubuntu/.local/bin/seedProfile
/home/ubuntu/.local/bin/setupConfigDir
ubuntu@h-dev:/workspace$ claude --version; codex --version; agy --version
2.1.302 (Claude Code)
codex-cli 0.163.0
1.4.2
```

> The CLI versions are **pinned by h-agent** (Claude `2.1.302`, Codex `0.163.0`;
> agy tracks latest). `H_AGENT_VERSION` fixes all three, so the image is
> reproducible down to the CLI release.

Re-run the image's own build-time check any time:

```console
ubuntu@h-dev:/workspace$ smokeTest
smokeTest: checking the image's entry points
  ok      h-agent --help exits 0
  ok      h-agent probeProvider --help exits 0
  ok      seedProfile --help exits 0
  ok      setupConfigDir --help exits 0
  ok      claude is on PATH
  ok      codex is on PATH
  ok      agy is on PATH
  ok      ~/.claude.json parses as JSON
  ok      ~/.claude/settings.json parses as JSON
  ok      ~/.codex/config.toml parses as TOML

smokeTest: all checks passed

  This proves only that the entry points exist and start. It does not run a
  model, use credentials, or touch the network, and it says nothing about
  whether any CLI behaves correctly once it is running.
```

---

## 5. The seeded config

h-agent seeded the unattended defaults into this user's home — telemetry off,
`mcp__*` denied, attribution blanked, first-run dialogs answered:

```console
ubuntu@h-dev:/workspace$ cat ~/.claude/settings.json
{
  "promptSuggestionEnabled": false,
  "awaySummaryEnabled": false,
  "preferredNotifChannel": "notifications_disabled",
  "fileCheckpointingEnabled": false,
  "agentPushNotifEnabled": false,
  "skipDangerousModePermissionPrompt": true,
  "copyOnSelect": false,
  "spinnerTipsEnabled": false,
  "timeFormat": "24-hour",
  "outputStyle": "Concise",
  "statusLine": {"type": "command", "command": "~/.claude/statusline.pl"},
  "modelSettings": {
    "claude-sonnet-5-5": {"autoCompactWindow": 500000},
    "claude-opus-4-8": {"autoCompactWindow": 500000}
  },
  "disableBundledSkills": true,
  "enableAllProjectMcpServers": false,
  "attribution": {"commit": "", "pr": "", "sessionUrl": false},
  "permissions": {"deny": ["mcp__*"]},
  "env": {
    "DISABLE_TELEMETRY": "1",
    "DISABLE_ERROR_REPORTING": "1",
    "DISABLE_FEEDBACK_COMMAND": "1",
    "CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY": "1"
  }
}
ubuntu@h-dev:/workspace$ cat ~/.codex/config.toml
check_for_update_on_startup = false
approval_policy = "never"
sandbox_mode = "danger-full-access"
```

> None of this is a login — the CLIs still ask you to authenticate (next step).
> `skipDangerousModePermissionPrompt`, `approval_policy` and `sandbox_mode` are
> what let the agents run unattended; the `deny: ["mcp__*"]` and blanked
> `attribution` are the safe defaults.

---

## 6. Authenticate

No credentials are baked into the image. The simplest non-interactive way is to
hand Claude Code an OAuth token through the environment:

```console
ubuntu@h-dev:/workspace$ export CLAUDE_CODE_OAUTH_TOKEN=sk-ant-{YOUR_KEY}
```

> Generate the token from your Claude account and keep it secret — never commit
> it. Interactive sign-in (`claude`, or `gh auth login` for GitHub) works too,
> and the compose volumes persist either across `--rm`.

---

## 7. Launch an agent

`h-agent` is the launcher — it starts a CLI with the right unattended flags so
you don't have to remember each one. Its `--help` shows the full surface (and
its own banner):

```console
ubuntu@h-dev:/workspace$ h-agent --help
  ██╗  ██╗      █████╗  ██████╗ ███████╗███╗   ██╗████████╗
  ██║  ██║     ██╔══██╗██╔════╝ ██╔════╝████╗  ██║╚══██╔══╝
  ███████║     ███████║██║  ███╗█████╗  ██╔██╗ ██║   ██║
  ██╔══██║     ██╔══██║██║   ██║██╔══╝  ██║╚██╗██║   ██║
  ██║  ██║     ██║  ██║╚██████╔╝███████╗██║ ╚████║   ██║
  ╚═╝  ╚═╝     ╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚═╝  ╚═══╝   ╚═╝

  h-network/h-agent // unattended launcher for claude · codex · agy

usage: h-agent [claude|agy|codex] [args...]
       h-agent fork [claude|codex] [session-id]
       h-agent probeProvider <url> [model-id]
       h-agent --log [agent-name]

  claude   --dangerously-skip-permissions, tools limited to
           Bash/Read/Write/Edit/Glob/Grep
  agy      --dangerously-skip-permissions
  codex    --dangerously-bypass-approvals-and-sandbox
  fork     fork a session into a new one, leaving the original untouched;
           with a session id forks that one, otherwise the most recent
  probeProvider
           verify that an endpoint serves Claude's Anthropic protocol
  --log    print the capture log (AGENT_CAPTURE_FILE); optionally filtered
           to one CLI (claude/codex), AGENT_NAME label, or session id

With no CLI named, starts $AGENT_CLI (default: claude).
Any further arguments are passed straight to the chosen CLI.

Environment:
  AGENT_CLI               default CLI when none is named (default: claude)
  AGENT_SKIP_PERMISSIONS  1 (default) skips approval prompts; 0 keeps them
  AGENT_CLAUDE_TOOLS      claude's tool list (default:
                          "Bash Read Write Edit Glob Grep"; empty = unrestricted)
  AGENT_EFFORT            claude reasoning effort (default: high; empty = model
                          default). One of low, medium, high, xhigh, max
  AGENT_CAPTURE           1 (default) logs agent hook events; 0 disables
                          (claude and codex)
  AGENT_CAPTURE_FILE      capture log path
                          (default: ~/.local/state/h-agent/commands.jsonl)
  AGENT_NAME              instance label recorded as "name" in each log entry
                          (for distinguishing agents spun up by a framework)
```

Then start one:

```bash
h-agent            # $AGENT_CLI (default claude), unattended flags applied
h-agent codex      # or name the CLI
```

---

## You're set

That's a clean install end to end: a verified image, the agent CLIs on `PATH` at
h-agent's pinned versions, config seeded, and the launcher ready. Running `tmux`
gives you the branded workspace — a brand badge in the status bar and a
`h-network/base · session` window title.

For the launcher itself — `fork`, the command-capture log (`--log`),
`probeProvider`, named profiles (`seedProfile` / `setupConfigDir`) and pointing
Claude at a local inference endpoint — see the
**[h-agent wiki](https://github.com/h-network/h-agent/wiki)**. base's job ends at
a ready environment; h-agent owns the agent workflow.

---

## Appendix: the volume gotcha

`~/.claude` and `~/.codex` are persistent named volumes. Config is seeded into
them at **build** time, but a named volume is seeded only when **first created**.
After pulling or building a newer image, recreate the volumes to pick up the
re-seeded config (this also clears stored logins):

```bash
docker compose down -v
```
