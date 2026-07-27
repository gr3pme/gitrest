# gitrest — Alexa skill + Git-integration payload test bed

A **valid Alexa-hosted (Node.js) skill package** used as a test bed for git-integration
vulnerabilities, mapped to nopnop's ["The gift that keeps giving: Exploiting Git
Integrations in Cloud Services"](https://nopnop.pro/2026/06/17/exploiting-git-integrations-in-cloud-services/)
(Jun 2026).

## Branch layout

| Branch | Contents | Purpose |
|--------|----------|---------|
| `main` | **clean valid skill only** (no payloads) | T0 baseline — must import green before any payload is tested |
| `payloads/all` | clean skill + every payload at once | reference; also used to test "all primitives in one import" |
| `symlink-payload` | `symlink_to_root -> /` | checked out only when testing the symlink-to-root primitive (T6) |

## Why `main` is clean

The Alexa-hosted "Import skill" flow clones the repo, validates the skill package,
runs `npm install` in `lambda/`, and pushes the repo to AWS CodeCommit. Several
payloads can interact with that pipeline (a root `package.json` can confuse Node
project detection; a `file:`-style npm dep can be rejected by the build sandbox;
a folder literally named `--pathspec-from-file=` can break any `git add` the
importer runs). So `main` is kept pristine to guarantee import success (T0), and
payloads are re-introduced **one at a time** to isolate both trip-wires and
primitive firings.

## Valid skill structure (on `main`) — ASK CLI v1 format

Mirrors the canonical `alexa-samples/skill-sample-nodejs-hello-world` repo that
imports cleanly into Alexa-hosted. The critical detail: `apis.custom.endpoint`
uses `sourceDir` + `uri: "ask-custom-<name>-default"` — **not a Lambda ARN**
(a real/placeholder ARN here is rejected by the importer with a generic
"there was an issue creating the skill" error).

```
gitrest/
├── .ask/config                                 # deploy_settings (empty)
├── .gitignore                                  # node_modules/, package-lock.json, .DS_Store
├── skill.json                                  # root manifest (v1), endpoint.sourceDir=lambda/custom
├── models/en-US.json                           # interaction model
└── lambda/custom/
    ├── index.js                                # ask-sdk v2 Hello World handler
    └── package.json                            # ask-sdk-core + ask-sdk-model
```

Satisfies Alexa-hosted git-import requirements: ≤50 MB, Node.js, `en-US`
interaction model + response code, handler at `lambda/custom/index.js`,
`endpoint.sourceDir` pointing at the lambda dir.

## Payloads (on `payloads/all`, re-introduced to `main` one at a time)

All payloads are non-destructive + observable (stderr echoes / symlinks / marker writes).

| Payload | Primitive | Trigger | Signal |
|---------|-----------|---------|--------|
| `vendor/lib/` | Buried bare repo + `core.fsmonitor` | git cmd run from inside `vendor/lib/` | stderr `Pwned: fsmonitor fired as uid=…` |
| `--pathspec-from-file=/app/.status_server_token` | Argument injection (`git add`/`rm`) | `git add`/`rm` with unescaped path | reads `/app/.status_server_token` as pathspec, leaks content in error |
| `lambda/custom/package.json` `"kascia":"../"` | npm local-dep symlink | `npm install` in `lambda/custom/` | `lambda/custom/node_modules/kascia` → repo root; read `.git/config` via it |
| `hooks/` (21 hooks) | `core.hooksPath` RCE | `core.hooksPath=./hooks` + any hook git op | stderr `Pwned: <hook> fired as uid=…` |
| branch `symlink-payload` `symlink_to_root -> /` | Symlink-to-root | checkout with `core.symlinks=true` | `symlink_to_root` → `/`; repo-boundary escape |

## Test-case checklist (T0–T9)

- **T0** — Import `main` (clean). Must succeed. If it fails, the skill structure itself is wrong (not a payload). Paste the error.
- **T1** — Fingerprint git backend: CLI git (fsmonitor/hooks/config fire) vs JGit/libgit2/go-git (inert → use symlink+npm chain).
- **T2** — Buried bare repo / fsmonitor (uid+hostname leak).
- **T3** — Argument injection → file read.
- **T4** — npm symlink created in `lambda/node_modules/kascia`.
- **T5** — `.git` blacklist bypass + `.git/config` read (direct vs via symlink).
- **T6** — Flip `core.symlinks`, checkout `symlink-payload` → repo-boundary escape / cross-tenant.
- **T7** — `core.hooksPath=./hooks` RCE.
- **T8** — `~/.ssh/config` ProxyCommand (when `.git/` unwritable).
- **T9** — File-primitive escalation matrix (write/append/delete/read → git).

## Import URL
```
https://github.com/gr3pme/gitrest.git
```
Default branch `main` (clean). Switch the GitHub default branch to test a payload branch.