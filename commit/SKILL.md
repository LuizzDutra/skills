---
name: commit
description: "Use when committing: follow repository conventions, defaulting to pt-BR unless English predominates."
license: MIT
metadata:
  author: LuizzDutra
  version: "1.4.0"
---

# Commit

Turn the current repository changes into one or more well-formed commits.
Nothing lands until the message and the file list are agreed.

## When to Use

- The user asks to commit, save, or "ship" the current changes.
- A task is finished and the diff is about to be staged.
- **Skip for:** amending someone else's unpushed commit the user is still
  editing, or repos whose history uses a different convention — match that
  style instead (step 5).
- A merge commit is still a commit under this workflow, but the state around
  it is different: if you are finishing a merge, resolve the conflicts first
  and run repository checks before and after the merge commit.

## Workflow

1. `git status --short` first — `git diff HEAD` never shows untracked files.
   Review filenames first. Only inspect staged and unstaged diffs after the secret check.
2. If nothing is staged but work is unstaged, ask before staging. Stage by
   explicit path, never `git add -A` on a repo you have not inspected.
3. Secret check — do it before staging, every time, even for a "quick
   commit". List the exact paths, then stop if any basename is a dotenv file,
   `auth.json`, `service.json`, `*.key`, `*.pem` or `*.local.json(c)`:
   ```bash
   git status --short
   git diff --cached --name-only
   ```
   Never open a suspicious file to decide. For cleared paths, review
   `git diff --cached` (staged) and `git diff` (unstaged).
4. **Comment check** on Python diffs. Read `../comment-hygiene/SKILL.md`
   relative to this file. Set `SKILL` to that skill's absolute directory and
   run `python "$SKILL/scripts/comment_scan.py" --staged` from the target repo. The scan reads only the added lines, so legacy
   hits in the tree never appear. A process marker (`P1.5`, `S-10`, `CHK-8`,
   `OQ-2`) or a commit hash in a **new** comment or docstring is not committed
   as-is: rewrite it to state the fact, or delete the sentence. If the marker
   sits in a contract docstring (a FastAPI route handler or a `BaseModel`),
   the generated schema must be regenerated in the same commit. For other
   languages, apply the same rule by eye.
5. `git log --oneline -10` — judge the convention by the bulk of recent
   history, not by one prefixed commit: a single `feat:` among plain messages
   still means the repo is non-conventional. If it does not follow Conventional
   Commits, match its existing capitalization and prefix style. In either
   format, judge language by the descriptions, ignoring types and scopes.
6. Classify the change, propose the message, and commit after approval. If
   the user said "commit" and the change is unambiguous, skip the approval
   step for the message only — never for the secret check. In a fresh clone,
   check `git config user.email` before the first commit — an unset identity
   fails the commit after everything is staged. If unset, set
   `user.name`/`user.email` repo-local (no `--global`), copying both from the
   repo's own history (`git log -1 --format='%an <%ae>'`).

## Message format

```
<type>(<scope>): <description>

<body>
```

- **type**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`,
  `build`, `ci`, `chore`, `revert`
- **scope**: optional, affected area (e.g. `config`, `skills`)
- **description**: imperative, lowercase first letter, no trailing period,
  ≤ 72 chars
- **language**: follow the user's explicit language request first. Otherwise,
  use **English** for both `description` and `body` if a majority of the
  descriptions reviewed in step 5 are in English. Default to **pt-BR**
  when history is missing, tied, or unclear. `type`, `scope` and the
  `BREAKING CHANGE:` footer stay in English.
- **body**: optional; explain *why*, not *what* — the diff shows the what.
  Wrap at 72 chars. State what the code now guarantees, never the process that
  produced the change ("a revisão apontou três furos", "a primeira tentativa
  falhou"): the log's reader never saw the review or the chat, and that history
  belongs to `git log` and the ADR — not to the message.
- **Structural commits carry the consequences in the body.** For a move, rename or
  split, the diff is a wall of R-lines; list the semantic shifts it hides (path
  indices that changed meaning, dirs newly in lint scope, build context that
  changed, duplicate config entries that collapsed) — that is the why the diff
  cannot show.

Example:

```
fix(skills): impede leitura de .env pela ferramenta de terminal

O guard embutido cobria apenas as ferramentas de arquivo, deixando `cat .env`
passar. O hook bloqueia por basename em qualquer ferramenta.
```

## Rules

- One logical change per commit; offer to split unrelated changes. When one file accumulates
  fixes for several findings that deserve separate commits, stage per hunk: take the file's
  `git diff -U3`, cut a patch file keeping only the hunks of the current commit, and apply it
  with `git apply --cached` — `git add` by path drags the other findings' hunks into the first
  commit, and untangling them after the fact means rewriting history. Commit the shared-file
  hunks that earlier commits depended on FIRST, or later splits hit conflicts.
- Never amend, rebase, or force-push commits that are already pushed without
  explicit confirmation. Amending your own unpushed commit is the move when
  the user asks to redo it ("refaça o commit") — keep the message in a temp
  file and pass `-F`, so pt-BR text survives shell quoting. Leave force-pushes to the user.
- Run the repository's own checks before committing when they are cheap
  (tests, lint, build) — the FULL gate command, never the subset you believe you touched:
  lint scope covers paths outside the edited files (scripts/, generated docs), and a violation
  there, e.g. a long `help=` string, leaves HEAD red for the next session. For anything larger,
  request a code review instead of improvising a verification pass.
- When the verification gate runs after staging, snapshot the index with `git write-tree`
  before the gate and compare the id again right before `git commit` — a stray `git add`
  during the gate lands silently in the commit. Scope temporary git plumbing variables to
  their command (`VAR=... cmd`), never `export`: an exported `GIT_INDEX_FILE`
  affects every later Git invocation in the same shell until unset.
- New comments and docstrings follow `comment-hygiene`: no plan, step, check or
  commit reference — state the fact or delete the sentence. The history of how
  the code got here belongs to the message and the ADR, not to the code.
- Do not commit generated artifacts, editor noise, or files the user did not
  mention. When in doubt about a hunk, ask.
- Propagating a fix to sibling branches: land the commit on the ancestor branch
  and confirm the topology with `git merge-base --is-ancestor <fix-branch>
  <target>` before promising what each merge brings — when the target descends
  from the fix branch, the merge adds only that commit (no cherry-pick or
  rebase), but still inspect the merge's diff and confirm it is that one commit
  before reporting it as done. For a multi-hop chain, repeat these checks at each merge.
- Push stays with the user: after landing a change (plain commit or a chain
  of merges), do not `git push` — close by reporting each branch's state
  (`git rev-list --left-right --count origin/<b>...<b>`) and let the user
  push.
