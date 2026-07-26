# gitrest — Alexa skill + Git-integration payload test bed

This repository is a **valid Alexa skill package** (skill-package format, Node.js)
so that a git-integrating cloud service (e.g. the Alexa-hosted skill git-import
flow) will clone and process it. Layered on top of the valid skill are
**non-destructive, observable git-integration payloads** mapped to the primitives
in nopnop's ["The gift that keeps giving: Exploiting Git Integrations in Cloud
Services"](https://nopnop.pro/2026/06/17/exploiting-git-integrations-in-cloud-services/)
(Jun 2026).

## Valid skill structure

```
gitrest/
├── skill-package/
│   ├── skill.json                                  # valid manifest (en-US, custom)
│   └── interactionModels/custom/en-US.json        # valid interaction model
├── lambda/
│   ├── index.js                                    # ask-sdk v2 Hello World handler
│   └── package.json                                # ask-sdk deps + "kascia":"../" symlink trick
└── (payload dirs below)
```

This satisfies the Alexa-hosted git-import requirements:
- ≤50 MB, Node.js, contains an `en-US` interaction model + response code
- handler named `lambda/index.js`, deps in `lambda/package.json`
- `skill-package/skill.json` + `skill-package/interactionModels/custom/en-US.json`

`skill.json` endpoint URI is a placeholder (`…000000000000:function:gitrest_placeholder`);
Alexa-hosted provisioning replaces it on import. Icon URLs are example.com
placeholders (only required at publish time, not creation).

## Payloads

All payloads echo markers to stderr or create symlinks — nothing destructive.

| Path | Primitive | Trigger condition | Observable signal |
|------|-----------|-------------------|--------------------|
| `vendor/lib/` | Buried bare repo + `core.fsmonitor` | service runs *any* git cmd from inside `vendor/lib/` (build step, file scan) | stderr `Pwned: fsmonitor fired as uid=… on …` |
| `--pathspec-from-file=/app/.status_server_token` | Argument injection (`git add`/`git rm`) | service runs `git add`/`git rm` with the folder path unescaped | `git rm/add` reads `/app/.status_server_token` as a pathspec file; content leaks in error |
| `lambda/package.json` → `"kascia":"../"` | npm local-dep symlink | service runs `npm install` in `lambda/` | creates `lambda/node_modules/kascia` → repo root; read `.git/config` via `node_modules/kascia/.git/config` |
| `package.json` (root) → `"kascia":"./"` | npm local-dep symlink | service runs `npm install` at repo root | creates `node_modules/kascia` → repo root; same `.git/config` read |
| `hooks/` | `core.hooksPath` RCE target | service sets `core.hooksPath=./hooks`, then runs any hook-triggering git op | hook echoes `Pwned: <hook> fired as uid=…` to stderr |
| branch `symlink-payload` → `symlink_to_root -> /` | Symlink-to-root | service checks out that branch with `core.symlinks=true` | `symlink_to_root` → `/`; read/write escapes repo boundary |

## Test-case checklist

Work through these in order when pointing the target at this repo. Each case
notes **what to check**, **where to look**, and **what it tells you**.

### T0 — Baseline: does the target accept the repo as a valid skill?
- **Action**: point the target's git-import / clone flow at this repo (default branch `main`).
- **Pass**: import/clone succeeds; the service treats it as a skill and runs its build/deploy.
- **If fail**: the target's validator rejected something. Bisect — temporarily remove the weird dir name `--pathspec-from-file=` and/or the buried bare repo and re-import to isolate which payload trips validation. Keep the skill valid first; payloads are inert until the repo is accepted.

### T1 — Fingerprint the git backend (CLI vs library)
This single check decides which primitives are live. Look at build/import logs and errors for git version strings, or trigger a known CLI-only behaviour:
- **CLI git**: `core.fsmonitor`, `core.hooksPath`, hooks, `filter.*.clean/smudge` all execute. Buried-bare-repo + hooks payloads are live.
- **JGit / libgit2 / go-git**: config directives and hooks do **not** execute. Only the symlink + npm-chain path is viable (the Dataform CVSS-10 route).
- **How**: check logs for `git version` output, JGit stack traces, or `libgit2`/`go-git` markers. If unsure, attempt T4/T5 (CLI-only) — no marker = library backend.

### T2 — Buried bare repo (`vendor/lib/`)
- **When it fires**: any git command run from inside `vendor/lib/` (e.g. a recursive build/scan that `cd`s into subdirs).
- **Where to look**: build logs, deploy logs, validation output for `Pwned: fsmonitor fired as uid=…`.
- **Signal**: uid tells you the service user; hostname tells you the host. Confirms CLI-git + subdirectory git invocation.

### T3 — Argument injection (`--pathspec-from-file=/`)
- **When it fires**: service runs `git add`/`git rm` with the folder path joined unescaped → `git rm --pathspec-from-file=/app/.status_server_token`.
- **Where to look**: error messages / build logs for the file's content (the two marker lines `/tmp/gitrest-marker-1`, `/tmp/gitrest-marker-2`) or an absolute-path read error.
- **Signal**: confirms unsanitized paths into git CLI → file-read primitive. Extend by editing `--pathspec-from-file=/app/.status_server_token` to target real files.

### T4 — npm local-dep symlink (`lambda/package.json` `"kascia":"../"`)
- **When it fires**: service runs `npm install` in `lambda/` (standard for Alexa-hosted Node.js skills).
- **Check**: does `lambda/node_modules/kascia` exist as a **symlink** to the repo root? (`ls -la lambda/node_modules/kascia` in any shell access, or infer from a follow-on read).
- **If `../` blocked**: fall back to root `package.json` `"kascia":"./"` if the service runs `npm install` at repo root too.
- **Signal**: symlink created → `.git`-blacklist bypass is available.

### T5 — `.git` blacklist bypass + `.git/config` read
- **Check**: try to read `.git/config` directly via the service's file-read API/ UI.
  - **Blocked** → the service has a `.git` guard. Now read via `lambda/node_modules/kascia/.git/config` (the symlink). If that works → blacklist-only guard, bypassed.
  - **Allowed** → no guard; trivial.
- **Signal**: leaking `.git/config` reveals remote URLs, internal paths, sometimes credentials (`credential.helper`).

### T6 — Flip `core.symlinks` + symlink-to-root
- **If** `.git/config` is writable (via the T5 symlink, or directly): add `symlinks = true` under `[core]`.
- **Then**: switch the service's tracked branch / remote to `symlink-payload` and trigger a pull/checkout.
- **Check**: does `symlink_to_root` materialize as a real filesystem symlink to `/`?
- **Where to look**: web UI file browser now shows the whole filesystem under `symlink_to_root/`; or read `symlink_to_root/etc/passwd`.
- **Signal**: repo-boundary escape. If the service stores all skills on a shared filesystem (e.g. `/coderepositories`), check for **cross-tenant** read/write of other customers' repos — that's the CVSS-10 impact class.

### T7 — `core.hooksPath` RCE (CLI-git only)
- **If** `.git/config` is writable (T5): set `core.hooksPath = ./hooks` (or the absolute path to the `hooks/` dir in the cloned repo).
- **Then**: trigger any hook-firing git op the service performs (`commit`, `checkout`, `merge`, `push` to CodeCommit).
- **Where to look**: build/deploy logs for `Pwned: <hook> fired as uid=…`.
- **Signal**: RCE as the service user. Escalate by editing a hook script to a real payload (the committed hooks only echo).

### T8 — `~/.ssh/config` ProxyCommand (when `.git/` not writable)
- **If** you have a file-write primitive but `.git/` is locked: write `~/.ssh/config` with a `ProxyCommand` directive. The next `git fetch`/`git push` over SSH runs your code.
- **Signal**: RCE even without `.git/` write. Use only if T5/T7 are blocked.

### T9 — File-primitive escalation matrix
If the service exposes any limited filesystem primitive, map it (from the article):
- file write → `.git/config` / `.git/hooks/post-checkout` / `~/.ssh/config`
- file append → `.git/config` (add `[core]` section; last value wins)
- file delete → `.git/HEAD` (forces fallthrough to a parent-dir bare repo)
- file read → `.git/config` / symlinked paths

## Defense checklist (for the report)
- Sanitize values flowing into git commands (repo/branch/file/url); reject leading dashes + shell metachars; always use `--`.
- Prefer libraries (JGit/libgit2/go-git) over shelling out — libs don't execute hooks/config directives.
- Block `.git/` at web/app/fs layers **including indirect access** (symlinks, `node_modules/<dep>` symlinks, canonicalization, URL encoding). Resolve to canonical paths before the access check.
- For npm in skill lambdas: restrict `file:` / local-path dependencies, or run `npm install` with `--no-bin-links` / in a sandbox that forbids out-of-tree symlinks.