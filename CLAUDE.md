# ai_rules_fao

Generated from `src/*.md` by `tools/sync_rules.py`. Do not edit by hand.
Always-on rules only. Procedures are skills in `.claude/skills/`.

# faOtools hub repo map

## Hub root

`/home/feelwhy/Odoo` — one shared checkout per repo, plus `_worktrees/<repo>-<branch>` for the other branches. No live `OdooNN/` trees, no `tools-ports/`. Ignore `_archive/`.

## Workspace folders (typical faotools.code-workspace)

| Folder | Role |
|--------|------|
| `ai_rules` | Universal Cursor rules (generated) |
| `ai_rules_fao` | faOtools-specific rules (this repo) |
| `faotools_env` | Local Docker toolkit + master/worker deploy |
| `tools` | Apps-store modules (editable). The serie is the branch of the tree you edit |
| `support` | faotools.com / helpdesk DB custom addons |
| `system` | System modules |
| `odoo` / `enterprise` / `others` | Read-only reference unless explicitly asked |
| `odoo-apps-addons` | Independent apps-addons. Read-only: its developer changes it (`02-repo-boundaries`) |

## Active Odoo serie

Serie is the branch of the tree a target mounts, not the shared checkout. `env-up` mounts the shared checkout when it is already on that branch, otherwise the worktree that has the branch checked out (usually `_worktrees/<repo>-<branch>`; a detached one does not count). It does not check out the hub. A missing required tree stops the launch. There is no fallback to another serie.

```bash
cd /home/feelwhy/Odoo/faotools_env && ./local/env-serie.sh 18.0
```

That command prints each tree and moves nothing. **Never assume the shared `tools` checkout is 19.0.** “Change version” and “pull” are the skill `01-hub-serie`. Launch and test commands are `ai_rules` `30-command-vocabulary`.

Do not move single-version repos: `support`, `ai_rules`, `ai_rules_fao`, `faotools_env`. `odoo-apps-addons` has no `16.0`. `others` has no `20.0`. A missing tree is an error. Do not mount the copy baked into the image.

Edit the tree `env-serie.sh` prints. A fix in another checkout does not reach the container. Pull is `--ff-only` on the tree already on that branch. Dirty or diverged: stop, do not stash.

## Manifest version policy (hub)

- **tools**: a fix that ships in a release bumps the last number of `__manifest__.py` `version` on each serie, together with `exact_version`, unless the owner explicitly says not to (`11-manifest-version`). No release and no explicit ask: leave `version` alone.
- **faotools_env** `env_master`: bump when shipping a live upgrade.
- **odoo-apps-addons**: read-only. Do not edit its `__manifest__.py` (`02-repo-boundaries`).

## Who owns rules

- Universal coding / process → `ai_rules`
- Hub map, boundaries, packaging, local Docker, MCP, prepublishment, app releases → `ai_rules_fao`
- Stays in-repo: support SEO/MCP description/index/support-database/v19-migration/translations; tools email-suite / jstree; faotools_env deploy rules
- Translations: bans in `17-translation-gates`, glossary and TM in the skill `17-translations`, live apply in article 2139 via that skill. Icon HTML is `ai_rules` `18-xml-translate-html`.
- Demo data: skill `34-demo-data`. KnowSystem demo articles: skill `35-knowsystem-demo`.
- faotools.com FAQ (add or edit an FAQ article): article 2141, then the YAML part in `support` `.cursor/rules/knowsystem-faq.mdc`.
- A major port of the `tools` apps is not done when the last module group is green. The rest is the skill `36-major-version-port`.
- App releases: bans in `33-release-gates`, sequence in KnowSystem article 2137 via the skill `33-faotools-release`.
- Prepublishment: article 2138 via the skill `30-prepublishment-descriptions`.
- App documentation on `/docs`: article 2142 via the skill `38-module-docs`, which also holds the module-to-section table. App videos: article 2143 via the skill `39-module-videos`. Video covers and in-video cards: article 2161 via the skill `32-video-cover-design`.
- LinkedIn company-page posts: skill `37-linkedin-publications`. The owner publishes.

## Cloud Storage sync fields

Do not write sync fields by hand on any database, stand or live. That covers `ir.attachment` `cloud_key`, `sync_client_id`, `sync_cloud_folder_id`, and `url` / `owncloud_path` of a synced file; `clouds.folder` `cloud_key`; `clouds.snapshot` `snapshot`, `back_snapshot`, and `reverse_state`; and `clouds.queue` rows. Change the client only on the rule or folder, as in the UI, then run the normal folder update and sync. An exception needs the owner's explicit approval for one named recovery.

# Repository editing boundaries (faOtools hub)

- By default, ONLY create/modify/delete files under the **task’s target repo** (`tools/`, `support/`, `system/`, `faotools_env/`, …).
- Which repos to **read / search** for a given task context: see `03-repo-priority`.
- Treat `odoo/`, `enterprise/`, and usually `others/` as **read-only reference**. If a fix seems to require editing core, implement an override in the custom module, or ask for explicit permission.
- `life/` is a separate project (life.odootools.com). Do not read, edit, or commit it from this project.
- Do **not** change another workspace root unless the user explicitly names that repo/module or clearly requests editing outside the current target.
- A general feature request (“change how X behaves”) does **not** grant permission to edit sibling repos — prefer inheritance, JS `patch`, view inheritance, or an override inside the owning module.
- Preserve production / apps-store compatibility: model names, fields, XML IDs, config params, crons, mail templates, routes, and portal URLs stay stable unless the task changes them.

## odoo-apps-addons is read-only (hard ban)

We do not change `odoo-apps-addons`. Its developer does. Incident 2026-11-21: a chat pushed `cbaf767` (expired MCP session) straight to `19.0` without a PR and copied it onto master and faotools.com by hand. It never reached `17.0`, `18.0`, or `20.0`, and the developer did not know it existed.

- Do not edit, commit, push, revert, cherry-pick, branch, or open a PR in it. Any serie, any worktree, any file, `.po` included.
- Do not copy its files onto master, the worker, or a container by hand (`rsync`, `docker cp`, editing a volume).
- Reading is allowed: diagnose, cite `path:line`, run its tests in local Docker.
- A fix that seems to need it: write the task for the developer (symptom, how to reproduce, proposed change, series) and hand it to the owner. Stop there.
- Do not edit its `__manifest__.py` `version`. A release bumps `version` only in `tools` `__manifest__.py` (`11-manifest-version`); here only `exact_version` on faotools.com moves (`33-faotools-release`). New stored fields with no version bump are normal: not a developer mistake and not a task for them. A live update runs `-u` for every module whose files changed, not by version (`faotools_env` `redeploy-verify-live.mdc`).
- This outranks any other rule that lists `odoo-apps-addons` as editable or in a commit scope. A `module.release` on faotools.com is a live record, not a repo edit, and stays under `33-release-gates`.

## Commit / push scope (no repo named)

“commit”, “commit A/B…”, “push” **without a named repo** covers **every non-read-only hub checkout**.
Check them all and handle each one that has changes:

`tools`, `system`, `support`, `faotools_env`, `ai_rules`, `ai_rules_fao`

This is the one case where **all** repos are inspected regardless of task context — it overrides the narrow read scope of `03-repo-priority`.

**Never commit or push** `odoo`, `enterprise`, `others`, `odoo-apps-addons`. If they show changes, report them and ask — do not commit, do not revert (`ai_rules` `03-never-discard-wip`).

If the user names a repo (“commit tools”), only that repo.

Report each repo: branch, short SHA, pushed or not, and the repos with nothing to commit.

How to commit, test, and report is `ai_rules` `16-commit-workflow`.

# Repo analysis priority

The hub holds many checkouts, but a task almost always lives in one of them. Resolve the
context first (from the chat, the mentioned module/URL, or the MCP server in use), then read
and search the repos **in the listed order**. Repos that are not listed are **out of scope**
unless the user names them. `odoo` and `enterprise` are the exception: read them for core API and view truth.

| Task context | Analyze in this order |
|--------------|-----------------------|
| Public apps-store modules | `tools` > `system` |
| faotools.com public site / support / `faotools_env` deploy | `support` > `faotools_env` > `system` > `tools` |
| MCP module (`ai_mcp_server`) | `odoo-apps-addons` |
| faOtools app release | owning repo (`tools` or `odoo-apps-addons`) |

## Rules

- Stop as soon as the listed repos answer the question — do not keep widening the search.
- **Never** pull unrelated repos into the analysis: a `tools` task does not need `support`.
- Search `others` only when a third-party addon is part of the task.
- If the context is genuinely ambiguous, ask which product/repo is meant instead of grepping the whole hub.
- Where to write, and which repos are read-only, is `02-repo-boundaries`.

# Manifest Version

- A fix that ships in a release bumps the last number of `version` in each serie's `tools` `__manifest__.py`, together with that release's `exact_version`, unless the owner explicitly says not to (`33-faotools-release`). Do not invent an extra number. That bump is not a rule break (ticket 10716, `cloud_base`, 2026-11-29).
- With no release and no explicit request, do not touch `version`. Editing dependencies, assets, data, or metadata is not that request.
- **Port exception (19 → 20 only):** during the saas-19.4 stand-in (`Gx.3`), drop the
  serie prefix (`19.0.1.3.33` → `1.3.33`) so `check_version` does not set
  `installable=False` on `saas~19.4`. At `Fx` / phase 8, on real 20.0, write
  `20.0.` + that same tail. Do not invent a fourth number. See `ai_rules`
  `22-migrate-v19-to-v20` **Manifest version**.
- `odoo-apps-addons` stays read-only (`02-repo-boundaries`). Do not edit its `__manifest__.py`. The release still bumps `exact_version` on faotools.com.

# Boolean Settings Convention

- Every module setting is either `True` (turned on) or `False` (turned off, including "never selected"). No tri-state, no `None`-as-a-third-state handling.
- Boolean settings backed by `ir.config_parameter` must be declared as plain `fields.Boolean(config_parameter="...")` with **no `default=True`**. An unset/never-saved parameter must read as `False`.
- Read these parameters as real booleans, never by string-comparing to `"True"`/`"False"`. The way depends on the serie:
  - **17.0–19.0:** `safe_eval(icp.get_param(key, "False"))`.
  - **20.0 and newer:** `icp.get_bool(key)`. An unset parameter reads as `False`. There is no `get_param` in 20.0, so `safe_eval` is not needed. `get_bool` / `set_bool` are typed methods of `ir.config_parameter` (`odoo/addons/base/models/ir_config_parameter.py`), and `res.config.settings` uses them too.

```python
# 17.0-19.0
from odoo.tools.safe_eval import safe_eval

icp = self.env["ir.config_parameter"].sudo()
enabled = safe_eval(icp.get_param("my_module.some_flag", "False"))
if enabled:
    ...
```

```python
# 20.0 and newer
icp = self.env["ir.config_parameter"].sudo()
if icp.get_bool("my_module.some_flag"):
    ...
```

- Forbidden patterns anywhere in `tools/` modules, on every serie:
  - `get_param(key) == "True"` / `!= "True"`
  - `get_param(key) == "False"` / `!= "False"`
  - `if param is None: return True` (or similar tri-state fallback for a boolean)
  - `default=True` on a `fields.Boolean(config_parameter=...)`
- This is the reference implementation for the pattern: `knowsystem` `action_check_option` in `knowsystem/models/knowsystem_article.py`.
- Apply this convention consistently to every module in this workspace, not just the one currently being edited.

# Translation gates

A translation file in git is not a translation on the site. The glossary, paths, YAML keys, pic steps, and scripts are the skill `17-translations`. Read it when the task changes copy, `.po`, or `module.description`.

- Done means the live page or the live field no longer shows the English sentence. A loader return code and a report of “MISSING: 0” are not that proof.
- Screenshot titles need their own `pics` entries in the apply payload. Translating the guideline body leaves `/ru/` captions English (Google Drive, 2026-09-01, `Open the Google Auth Platform`). `module.pic.name` and `alt_name` are translated. The PNG stays English. Prove that both live fields equal the TM translation in each shipped language. "Differs from `en_US`" is not that proof: an old title's translation survives a rename.
- Changing English in a template leaves the new term empty on an existing database (Appointments `Any` / `Select`, 2026-09-09). The empty-term fill is part of the same change.
- YAML written in this checkout is not applied by the prepublication hook. That hook reads the copy already on the Functional container. The live apply is still required.
- Store HTML, GitHub manifests, and support mail templates stay `en_US`. KnowSystem article records and `/docs` stay English.
- A 19.0+ release changelog follows `33-release-gates`. Filling the app `.po` is not that translation (Appointments `1.3.33`, 2026-09-10).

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

# Live faOtools MCP

- The real live support database may be reachable through the MCP server for faotools.com. The namespace name depends on the host (`user-faotools`, `faotools`). If it returns needs auth or Unauthorized, connect using faotools_env `.cursor/rules/redeploy-verify-live.mdc` (MCP session) and call MCP directly. Do not ask the owner to log in.
- Use it when a task needs production truth that cannot be reliably inferred from code, such as current `ir.ui.view` contents, live website metadata, config parameters, cron state, or app/module records.
- Prefer read-only MCP checks unless the user explicitly asks to update live data.
- Before calling any MCP tool, inspect that tool's descriptor/schema and use the documented parameters.
- Treat live data as production data: do not expose secrets, tokens, customer-private details, or raw sensitive payloads in chat.
- If code and live behavior disagree, consider whether the module has not been upgraded, a view was customized in the database, or cached/generated content is stale.
- App releases (`module.release`): follow the skill `33-faotools-release`, which reads article 2137. Do not invent a parallel publish path.
- A fix plan for a faotools.com ticket starts from the ticket. Read `ai_analysis`, `ai_fix_prompt`, the description, and the chatter notes before writing a plan. If a plan is already there, retell it and check it (series, coverage). Do not write a new one. Every serie the owner named must be in the plan; a missing one is a wrong plan. "Above N" from the owner includes N (ticket 10716, 2026-11-29: every serie from 17.0).

## Customer email: only on an explicit ask (hard ban)

Never send, queue, or trigger an email to a customer or any external address unless the owner explicitly asked to send that email in this chat. "Fix the ticket", "update the ticket data", or "repair the demo" is not that ask. This covers `message_post` with partners, mail templates, `send_mail`, `mail.mail` `send()`, and any method that mails as a side effect (state changes, success paths of demo provisioning). Before such a call, check whether it mails. If it does, write the fields directly without the mail, or stop and ask. Incident 2026-12-08: ticket 10938 asked for a data fix; an agent replayed the demo success path, which posted «[Demo] Demo Opened» to the customer.

## Files: upload them yourself

The agent uploads every file itself. Never hand a PDF or image to the owner to attach (`linkedin.post` 6 and 7, 2026-11). The steps (inline, pre-signed PUT, binary fields, `requires_bearer_token`) are KnowSystem article 2140 in section `AI` on faotools.com. Read it through MCP before the first upload. Stop unless it is active and in section `AI` (id 157). Do not fall back to the upload page.

# Release gates

These bans apply even when the user did not say “publish a release”. The sequence, HTML samples, notes, YAML, and the translation step are KnowSystem article 2137 (`AI`), reached through the skill `33-faotools-release`. Read that article before any `module.release` write.

- Scope is apps in `tools` and `odoo-apps-addons` only. Refuse a release of an app from `support`, `life`, `system`, or `faotools_env`. A prepublication (`prepublish=True`) is only for a substantive change of the description: features, guidelines, alerts. A change of `exact_version`, or the release alone, is written straight on the public description, with no prepublication. When a substantive change is planned, create the prepublication in the same step as those edits; never an empty copy (ai_mcp_server 20.0 prepublication 1347, 2026-11-26, held only `exact_version` 1.2.9). Then edit only that prepublication and stop for the owner before apply. The stop message says where and what to check: the prepublication page URL (`website_absolute_url` of the prepublication), and for each change the section heading on that page and the old -> new sentence. "Check the prepublication" alone is not a stop message (prepublication 1347, 2026-11-26). On each serie that gets this release, bump the last number of `version` in `tools` `__manifest__.py` together with `exact_version`, unless the owner explicitly says not to (`11-manifest-version`). Do not edit `odoo-apps-addons` `__manifest__.py`.
- `commit_ids` are linked after publish (article 2137 steps 4–5). After writing them, read the release back and report the count from that read. A count that was not read back is not reported (releases 1275 and 1276, 2026-11-26, were reported with 7 and 8 linked commits while `commit_ids` were empty).
- A new serie: the changelog is published while the page is still hidden, then the page is made public. A public page with an empty changelog is a failed release.
- No serie named: release on every public serie whose branch has the change. Do not ask which serie. Each major serie bumps its own `exact_version` tail and, for `tools`, the last number of `__manifest__.py` `version`.
- Bump only the last number of `exact_version`, and the same last number of `tools` `__manifest__.py` `version`. Only the migration release to a new major serie copies the tail of the previous serie. Do not invent an extra number.
- Do not call Quick GitHub Update (`action_update_in_github_quick` / `action_update_in_github`) through MCP. That call commits per module and aborts the MCP transaction.
- Do not call `action_get_commits` through MCP either. It also commits, even when GitHub fails. Run it in `odoo shell` (article 2137).
- “Published” is allowed only after the live page for every shipped language has no new English sentence. A filled `.po` is not that (Appointments `1.3.33`, 2026-09-10, `/ru/` stayed English). A loader return code is not that. An encoding error in the shell payload means rewrite the payload and apply again (2026-09-28). Stop only when the user explicitly says to skip translations.
- A changelog icon has a space inside the tag, `<i class="fa ..."> </i>`. An empty `<i></i>` becomes `<i/>` and swallows the page (2026-08-23). The full rule is `18-xml-translate-html`.
