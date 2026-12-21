---
id: 20-local-docker
description: Local Odoo stays in Docker, and a chat must not leave databases or volumes behind
apply: always
---

# Local Database Access

Local Odoo runs **only** through `faotools_env/local/env-up.sh` and `env-shell.sh`. Never a host Python virtualenv or host `odoo-bin`. Commands, ports, and Mailpit are the skill `20-local-commands`.

Never store local database credentials, tokens, or connection strings in repository files.

## Lifecycle: leave nothing behind

- **Stop what you started.** When this chat is done with a target it launched, `./local/env-down.sh <target>`. Odoo containers are `restart: "no"`; nothing but Postgres, Mailpit and the registry proxy boots with Docker.
- **Busy target: copy it, do not wait.** Several stands run at once (`faotools_env/local/README.md`, "Locks"). When another chat is testing or changing a target you need, clone its database and filestore into a new database, start your own stack on a free port with the same image and mounts, and register it with `./local/env-review.sh keep <db> --hours N`. Do not wait for the other chat (incident 2026-12-21: a LinkedIn draft sat idle behind another chat's demo20e tests).
- **No hand-made stacks or databases.** Anything outside the target table is created by a script or registered at once: `./local/env-review.sh keep <db> --hours N`. Unregistered, `env-gc.sh` removes it after 12h.
- **The creator drops it.** A batch that creates databases drops them in the same batch. `env-up.sh --test` already drops its `test_*` clone. `./local/env-review.sh down <db>` removes a stack completely.
- **Remove containers with their volume.** `env-down.sh --remove`, `env-review.sh down`, or `docker rm -f -v`. Never `docker compose down` / `rm -v` alone: a container started with `--no-bind`, or an older container, can still leave the baked-addons volume behind. A normal launch does not create one.
- **Cleanup = `./local/env-gc.sh`** (dry run) then `--apply`. Never `docker system prune` / `volume prune --all`: they also delete the stopped containers and named volumes of other stacks.

## Serie + bind mounts

`env-up` mounts the shared checkout when it is already on the serie branch, otherwise the worktree that has the branch checked out (usually `_worktrees/<repo>-<branch>`; a detached one does not count). `env-up` does not check out the hub. Enterprise for the demo images (16–20 and cloud20) is the exception: on launch, `env-up` fetches that commit if the clone does not have it, and creates or moves `_worktrees/enterprise-<serie>-image`, detached at the commit in the image file `/mnt/extra-addons/enterprise/.faotools-git-rev`. The nightly job does not move that tree. A missing required tree stops the launch. There is no fallback to another serie. `./local/env-serie.sh <serie>` prints those paths and does not check out the hub or move a worktree.

A normal launch bind-mounts `faotools_env/addons/runtime` over the image's `/mnt/extra-addons`, so Docker does not copy the baked addon tree. `--no-bind` still gets the copy. Launch does not fetch, except the enterprise image commit above when it is missing from the clone. Nightly `env-git-daily` (05:00, retried hourly to 22:00) fast-forwards clean serie trees.

The same target again: only `./local/env-up.sh <target> --restart`. The rest of that case is `ai_rules` `30-command-vocabulary`.
