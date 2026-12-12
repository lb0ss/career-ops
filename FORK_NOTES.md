# Fork notes

This repo is a public fork of the original career-ops, made on 2026-12-11. These notes cover how it's
set up and how to keep it up to date.

## Setup

| Remote | Points to | Used for |
|---|---|---|
| `upstream` | https://github.com/santifer/career-ops | `git pull`: the original author's updates |
| `origin` | https://github.com/lb0ss/career-ops | `git push`: this fork |

- `main` tracks `upstream/main`, so a plain `git pull` gets the original author's updates.
- `remote.pushDefault = origin`, so a plain `git push` goes to the fork. Without it, git would try to
  push to the original author's repo and be rejected.
- Personal files are git-ignored and never reach the public fork: `cv.md`, `portals.yml`,
  `config/profile.yml`, `modes/_profile.md`, `data/`, `reports/`, `output/`, `jds/`.
- `templates/cv-template.terry.html` is untracked on purpose, because the fork is public. Its only
  other copy is the backup in `~/Documents/career-ops-backup/2026-11-20-projects/templates/`. Copy
  it there again after editing it.
- GitHub turns off Actions workflows on forks by default. Leave them off, so pushes don't run the
  original author's CI.

## Updating

```sh
git pull --ff-only   # the original author's latest
npm install          # git doesn't update node_modules; run it in web/ too if the web UI is installed
git push             # keep the fork in step
```

`--ff-only` updates only when `main` is simply behind upstream. When the branches have diverged, it
refuses and changes nothing, rather than merging them on its own. `git config pull.ff only` makes it
the default.

Update with `git pull` only. Don't use `node update-system.mjs apply`: it commits system files on
`main`, and those commits don't exist upstream.

career-ops' `AGENTS.md` tells every agent session to run `update-system.mjs check` and offer
"career-ops update available … Want me to update?" when a new release is out. The check is harmless.
Answer no, and run `git pull --ff-only` instead.

## Behind, ahead and diverged

Comparing local `main` with `upstream/main`:

| `main` has extra commits | `upstream/main` has extra commits | State | `git pull --ff-only` |
|---|---|---|---|
| no | no | up to date | nothing to do |
| no | yes | behind | fast-forwards |
| yes | no | ahead | nothing to pull |
| yes | yes | diverged | refuses |

Upstream adds commits nearly every day, so being behind is normal, and a pull fixes it. Diverging needs
a commit of this repo's own on `main` as well, and these are the ways to get one:

1. `update-system.mjs apply`, which commits system files on `main`
2. `capture-jd.mjs --commit` or `--push`. On a public fork, `--push` would also publish what it
   committed.
3. Committing on `main` by hand, or an agent session in this folder that commits
4. Editing the fork on GitHub (the web editor, or a merged pull request), then pulling that back
5. The original author force-pushing `main`. This is rare for this project, which uses a merge queue.

`origin/main` (the fork on GitHub) is a third branch and can drift on its own. If it gets a commit
the local copy doesn't have, `git push` is rejected until that commit is pulled.

## Rules

- Never commit on `main`. Change career-ops on its own branch: `git switch -c my-fix`.
- Keep personal data in the git-ignored files, and companion code in its own repo.
- A refused `git pull --ff-only` means one of these rules was broken. Find out which before doing
  anything else.

## Checks

```sh
git fetch --all
git status -sb                                         # main vs upstream/main
git rev-list --left-right --count main...origin/main   # main vs the fork: "ahead behind"
git log upstream/main..main                            # commits on main that upstream doesn't have
```

If `git log upstream/main..main` lists anything, decide whether to keep those commits (move them to a
branch) or drop them, before pulling.

## This file

`FORK_NOTES.md` is tracked by git but not committed. Committing it on `main` would cause the divergence
these notes describe.
