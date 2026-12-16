---
id: 01-hub-serie
description: Change the Odoo serie or pull hub repos (change version, switch branch, pull changes). Prints worktrees and does not check out the shared hub
apply: agent
---

# Hub serie discipline

The bans are always-on in `00-repo-map`. This skill is the command.

Each branch has its own working tree. The shared checkout is used when it is already on that branch. Otherwise it is the worktree that has the branch checked out, usually `/home/feelwhy/Odoo/_worktrees/<repo>-<branch>`. A detached worktree does not count. Launching Odoo mounts that tree and does **not** check out the shared hub.

## Rules

1. Before a `git checkout` the user explicitly asked for: `git status -sb` on the affected repos; respect `ai_rules` never-discard-WIP. `env-up` and `env-serie.sh` do not check out anything.
2. Do **not** assume the shared `tools` or `enterprise` checkout is on 19.0. Read the branch. The 19.0 tree may be a worktree.
3. A required repo with no tree on the serie branch is an error. Name the repo and the branch and stop. Do not fall back to another serie, and do not mount the copy baked into the image. The error prints the command that adds the tree. Run it only with the user's OK:
   `git -C /home/feelwhy/Odoo/<repo> worktree add /home/feelwhy/Odoo/_worktrees/<repo>-<branch> <branch>`
   (undo: `git -C /home/feelwhy/Odoo/<repo> worktree remove /home/feelwhy/Odoo/_worktrees/<repo>-<branch>`).
4. `support`, `ai_rules`, `ai_rules_fao` and `faotools_env` ship in a **single version**. Do not put them on 17.0/18.0.
5. Editing happens in the tree Docker will mount. A container that is already running keeps the code it started with until `env-up` recreates it.
6. Do not create parallel `tools-ports/` or `OdooNN/` checkouts. Do not add another worktree for a branch that already has one.
7. These absences are intentional: `odoo-apps-addons` has no `16.0` (demo16 and demo16e do not mount it); `others` has no `20.0` (demo20 and demo20e do not mount it).
8. `19_demo` and `20_demo` are separate branches for demo data. Their trees are `_worktrees/tools-<N>_demo` and `_worktrees/system-<N>_demo`. The `env-demo-*` scripts mount them, and read and write demo files there, never in the shared checkout. They re-render the target, so it serves the `_demo` code until the next `env-up`. A missing tree stops them (rule 3). They do not check out the shared hub.

## Command: “change version / switch branch to \<serie\>”

“change version to 16.0”, “change branch to 16.0”, “switch branch to 18.0”, “switch to 19”,
“let’s work on 17.0” are all the **same command**. A bare major number means `\<major\>.0`.

Run `faotools_env/local/env-serie.sh <serie>`. It prints the tree for each repo that serie mounts. It does not move the shared checkout. If it exits 1, a required tree is missing: report the name and stop.

Work in those trees. Do not `git checkout` the shared hub onto that serie.

- **If the user names repos** (“change tools to 16.0”), report and use only those trees.
- Single-version repos (rule 4) are never moved unless the user explicitly asks.
- Do not pull during this command. Nightly `env-git-daily` (05:00, retried hourly to 22:00) fast-forwards clean serie trees. Say if `env-serie.sh` reports a tree behind its last fetch.

## Command: “pull changes”

“pull changes”, “pull”, “update the repos” means: fast-forward each repo’s **current branch** from
its upstream.

- **No repo named → every hub checkout**, including the single-version ones (`support`, `ai_rules`,
 `ai_rules_fao`, `faotools_env`) and `odoo` / `enterprise`. Pulling only updates a
 read-only reference; it does not make it editable.
- **Repo named** (“pull tools”) → only that repo’s current checkout. **Branch named** (“pull 18.0”, “pull tools 18.0”)
 → fast-forward the tree that is already on that branch (the shared checkout, or `_worktrees/<repo>-<branch>`). Do not check out the shared hub. If that tree does not exist, stop and say so.

```bash
git -C "/home/feelwhy/Odoo/$r" pull --ff-only
```

- **`--ff-only`, always.** Never `merge`, `rebase`, `pull --rebase`, `reset --hard`, or force
 anything to make a pull land.
- **Skip and report, do not fix**, when a repo is dirty, detached, has no upstream, or has diverged
 (local commits the remote does not have — e.g. `tools` sitting “ahead 1”). Ask the user what to do
 with those; never stash or drop their commits (`ai_rules` never-discard-WIP).
- `git fetch` first when the upstream ref may be stale, or when the branch was just created locally
 from a remote serie branch.
- **Report per repo**: updated (with commit count / new HEAD), already up to date, or skipped with
 the reason.
- After pulling repos that Docker bind-mounts, remind that running containers keep the old code
 until restarted (`env-up`), and that a `-u <module>` upgrade may be needed for XML/asset changes.

## Where to edit

Edit the tree `env-serie.sh` prints for that serie. The shared `/home/feelwhy/Odoo/tools` folder is only the serie it is checked out on. A 19.0 fix made in the 18.0 checkout does not reach a 19.0 container.
