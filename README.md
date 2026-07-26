# gitrest — Git-integration payload test bed

Payload structures mapped to the primitives in
["The gift that keeps giving: Exploiting Git Integrations in Cloud Services"](https://nopnop.pro/2026/06/17/exploiting-git-integrations-in-cloud-services/)
(nopnop, Jun 2026). Each directory is a self-contained probe to fire against a
Git-integrating cloud service. **All payloads are non-destructive and observable**
(they write markers / echo to stderr) so behaviour can be confirmed without
harming the target.

## Payloads (branch: `main`)

| Path | Primitive | Fires when | Observable signal |
|------|-----------|------------|-------------------|
| `vendor/lib/` | Buried bare repo + `core.fsmonitor` | service runs *any* git command from inside `vendor/lib/` | stderr `Pwned: fsmonitor fired as uid=… on …` |
| `--pathspec-from-file=/` | Argument injection (`git rm`) | service runs `git rm` on a file whose path starts with this dir | `git rm` reads `/app/.status_server_token` as a pathspec file, leaks content in error |
| `package.json` | npm `file:./` local-dep symlink | service runs `npm install` on the repo | creates `node_modules/kascia` → symlink to repo root, bypasses `.git` blacklist for read/write of `.git/config` |
| `hooks/` | `core.hooksPath` RCE target | service sets `core.hooksPath` here, then runs any git op that triggers a hook | hook echoes `Pwned: <hook> fired as uid=…` to stderr |

## Payloads (branch: `symlink-payload`)

| Path | Primitive | Fires when | Observable signal |
|------|-----------|------------|-------------------|
| `symlink_to_root` | Symlink-to-root (needs `core.symlinks=true`) | service clones/checkout this branch with symlinks enabled | `symlink_to_root` → `/`; web UI read/write escapes repo boundary |

## How each was built

### Buried bare repo (`vendor/lib/`)
A bare repo's internal files (`HEAD`, `config`, `objects/`, `refs/`) sit directly
in the directory — no `.git/` subdir — so git tracks them as plain blobs (no
submodule gitlink). Config sets `bare = false` + `worktree = "worktree"` so git
treats it as a normal repo, then `core.fsmonitor` fires on the first working-tree
op (`git status`/`diff`). Reference: justinsteven's buried-bare-repo advisory.

### Argument injection (`--pathspec-from-file=/`)
Folder literally named `--pathspec-from-file=` containing `app/.status_server_token`.
When the service joins folder names and runs `git rm --pathspec-from-file=/app/.status_server_token`,
git reads `/app/.status_server_token` from the **filesystem root** (leading `/`),
parsing each line as a pathspec and leaking file content in the error message.

### npm local-dep symlink (`package.json`)
`"kascia": "./"` makes npm create `node_modules/kascia` as a symlink to the repo
root. Reading `node_modules/kascia/.git/config` resolves to the real `.git/config`,
bypassing a `.git`-prefix blacklist. From there, flip `core.symlinks=true` and
pull the `symlink-payload` branch to materialize a symlink to `/`.

### Symlink to root (branch `symlink-payload`)
`symlink_to_root -> /`. Only materializes as a real filesystem symlink when the
service's git has `core.symlinks=true` (JGit default is `false`; flip via the
`package.json` chain above).

### hooks/
Sample executable hook scripts (one per common hook name). Point a target's
`core.hooksPath` here; the next git op that triggers any hook echoes a marker.

## Defense checklist (from the article)
- Sanitize values flowing into git commands (repo/branch/file/url); reject leading dashes + shell metachars; always use `--`.
- Prefer libraries (JGit/libgit2/go-git) over shelling out to the CLI — libs don't execute hooks/config directives.
- Block `.git/` at web/app/fs layers **including indirect access** (symlinks, canonicalization, URL encoding).