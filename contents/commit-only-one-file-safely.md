[⬅️ Back to Table of Contents](https://github.com/mike-rambil/Advanced-Git/blob/main/README.md#commit-only-one-file-safely)

# Commit Only One File, Safely


![Category: Collaboration](https://img.shields.io/badge/Category-Collaboration-blue)
> Commit exactly one path with `git commit --only`, even when other files are already staged.

The beginner way is `git add <file>` then `git commit`. That commits **everything** in the staging area (the index), not just the file you added. If another tool, script, AI agent or teammate shares your working copy and has staged their own files, a plain `git commit` sweeps their changes into your commit.

`git commit --only -- <path>` commits just the path you name and leaves everything else in the index exactly as it was. Remember that a commit is local: nothing leaves your machine until you run `git push` as a separate step.


#### Command
```sh
git commit --no-verify --only -m "chore(api): update generated spec" -- path/to/file
```

#### Flags
- `-m "<message>"`: The commit message. Put it **before** `--`, otherwise it is read as a file path.
- `--only`: Commit only the paths listed after `--`, ignoring anything else that is staged. Other staged files stay staged for whoever staged them.
- `--`: Separates options from paths. Everything after it is treated as a file path, even names that start with `-`.
- `--no-verify`: Skips the `pre-commit` and `commit-msg` hooks. Optional: leave it out unless you have a reason (see Warnings).


#### Examples
- **Check first: see what is staged right now, including files you did not stage yourself.** 

 ```sh
git status
git diff --cached --name-only 
 ```
- **Commit one file and run hooks as normal (the usual choice).** 

 ```sh
git commit --only -m "docs: fix typo in setup guide" -- docs/setup.md 
 ```
- **Commit one generated file and skip hooks, after running the checks yourself.** 

 ```sh
git commit --no-verify --only -m "chore(api): update generated spec" -- path/to/file 
 ```
- **The beginner way, for comparison: commits EVERYTHING staged, not just this file.** 

 ```sh
git add path/to/file
git commit -m "chore: update file" 
 ```


#### Steps
1. See what is staged: `git status` or `git diff --cached --name-only`
2. Commit just your path: `git commit --only -m "<message>" -- <path>`
3. Confirm the commit holds only that file: `git show --stat HEAD`
4. Push when ready (commit is local only): `git push`


#### Warnings
- ⚠️ Order matters: `-m "<message>"` must come before `--`. Anything after `--` is treated as a path, so `-m` and your message are read as file names and the commit fails with `pathspec '-m' did not match any file(s)`.
- ⚠️ `--no-verify` is fine when you have already run the same checks yourself (lint, tests, message format), or the hook does not apply (for example, a generated file the linter cannot parse). It is NOT fine for skipping a failing check you have not fixed, or on a team that relies on hooks for secret scanning or formatting.
- ⚠️ `--only` commits the file's current working-tree content, not just the part you staged with `git add -p`.


#### ProTips
> [!TIP]
> When several people or tools share one working copy or index, make `--only -- <path>` your default. Your commit can't absorb anyone else's staged work.

> [!TIP]
> Pass several paths after `--` to commit a small, exact set: `git commit --only -m "msg" -- a.txt b.txt`.



#### Links
- [Official Docs: git commit](https://git-scm.com/docs/git-commit)
- [Official Docs: githooks](https://git-scm.com/docs/githooks)


#### Related Commands
- `git status`
- `git diff --cached`
- `git restore --staged <path>`
- `git push`


[➡️ Continue to Next Topic: Commit Ranges & Push-Safety Checks](https://github.com/mike-rambil/Advanced-Git/blob/main/contents/commit-ranges-push-safety-checks.md)

---

_Author: mike-rambil • Updated: 2026-12-11 • Tags: commit, staging, index, hooks, collaboration, safe_
