---
id: 31-prepublishment-screenshots
description: Screenshot conventions for faOtools module store pages
apply: agent
---

Copy, HTML structure, and the prepublication itself: the skill `30-prepublishment-descriptions` (KnowSystem article 2138).

# Screenshot Source: Real UI, Never Generated Images

- Never use image-generation tools (e.g. `GenerateImage`) for app-store screenshots. They are not real UI and must not be uploaded as `module.pic`/`module.description` assets.
- Capture screenshots from the enterprise stand in the hard gate below, showing the real views of the module being described.

# Hard gate: demo environment BEFORE any capture

**Do not run Selenium or upload PNGs until the demo environment passes the checks below.**

Order is mandatory:

1. **Enterprise stand** — `demo<N>e` (e.g. `env-up.sh demo19e`). Another rule may name a different enterprise stand (`36-major-version-port` `fx8_<group>e`; Cloud Storage `cloud20`). Do not capture on community `demo<N>`, even when the module runs without enterprise. Incident 2026-11-30: `odoo_menu_management` app favicon was captured on community demo19 and recaptured.
2. **Install stack** — `env-up.sh <stand> --install <modules>` (`--install` runs `odoo -i` before serving) for every app the shots need (`contacts`, `crm`, `sale_management`, `account`, target module(s), Lost Messages app when routing shots are planned).
3. **Enable every product toggle** — all suite + dependency settings ON (see *Demo data requirements*).
4. **Seed rich demo data** — `support/devops/seed_screenshot_env.py --url <url> --db <db>` (extend it when the shot plan needs more records). The script defaults to the old community stand (`--url http://127.0.0.1:8020`, `--db screenshot_suite_19`; `support/devops/seed_screenshot_env.py:495-496`). Pass the URL and database that `env-up.sh` prints for this stand. For `demo19e` that is database `odooallapps19e.odootools.com` and port `18191` (`faotools_env/local/lib/common.sh`). `demo<N>e` is a shared database: before seed or capture, follow `07-parallel-sessions` and check the stand is free. Minimal/empty seed is **not** acceptable for suite modules.
5. **Verify assets & icons** — app switcher, systray, and field widgets must render real icons (see *Web assets & app icons*). **Block capture** if the home-menu shows the generic wireframe cube or repeated `default_icon_app.png` tiles.
6. **Walk the shot plan** — manually or via a dry-run checklist: every planned PNG must have its target view open, populated, and the feature control visible *before* automating capture.
7. **Only then capture** — Selenium/`capture_suite_screenshots.py` with the same `--url` and `--db`. Its defaults are the same community stand (`capture_suite_screenshots.py:682-683`).

If demo seeding or asset warmup is incomplete, **stop and fix seed/scripts first** — never ship “placeholder” screenshots and iterate later.

# Hard ban: every serie gets its own frames

- Each frame that shows the Odoo interface, in a description (`module.description` / `module.pic`) or in the docs (`/docs`), is captured on the stand of the serie it is attached to: 17.0 on `demo17e`, 18.0 on `demo18e`, and so on.
- Never attach one `ir.attachment` or one file to the descriptions or docs of different series. Never copy the frames of one serie into another.
- Only a frame without the Odoo interface (a window of the external service, a provider console) may be reused.
- Done only when, on each serie, every frame with the Odoo interface has its own attachment, and that attachment shows the interface of that serie.

Incident 2026-12-22: the Zoho WorkDrive screenshots were captured once on 19.0 Enterprise (stand `zoho19e`), and the same attachments 476751–476761 were attached to the 17.0, 18.0, and 20.0 descriptions (`module.description` 1361, 1360, 1359). The plan said "as with Box, all 4 pages are the same".

# Capture Pipeline (local Odoo + headless Chrome)

1. Start the enterprise stand from the hard gate (`env-up.sh demo<N>e`, or the enterprise stand another rule names). `support/devops/docker-compose.screenshot.19.yml` and `setup_screenshot_stack.sh` run community Odoo — do not capture there.
2. Install the target module(s) with `env-up.sh <stand> --install <modules>`. Do not fall back to a host `odoo-bin` (host Python lacks Odoo's deps such as `passlib`).
3. Complete the **demo gate** above (enterprise stand → install apps → enable toggles → seed → verify icons → walk shot plan).
4. Drive headless `google-chrome` via Selenium (`pip install selenium` in a local venv, e.g. `/tmp/screenshot-venv`) to log in and open each view/action, then `driver.save_screenshot(...)`.
5. Run **QA reject checks** on every PNG before upload (see below).
6. Reference scripts: `support/devops/seed_screenshot_env.py`, `support/devops/capture_suite_screenshots.py`, `support/devops/apply_screenshot_legends.py`. Always pass `--url` and `--db` from the `env-up` printout; seed and capture default to port `8020` and database `screenshot_suite_19`.

# Demo data requirements (rich consultant demo, not smoke test)

The enterprise stand must look like a **prepared sales demo**, not a fresh install with one row per model.

## Global demo persona

- **Demo user:** `olivia.chen@example.com` / `demo` (**Olivia Chen**) — never `admin` in screenshots.
- Grant every group needed for the shot plan: Settings, CRM/Sales/Project/Contacts apps, Discuss drafts, Email From manager, Lost Messages, message edit/delete, internal thread, citing, routing.
- **Company:** “My Company” with logo if available; disable onboarding tours (`tour_enabled=False`).

## Minimum narrative (Messaging Suite baseline)

Seed a coherent story buyers recognize:

| Entity | Purpose |
|--------|---------|
| **Jane Customer** (`jane@example.com`) | Primary contact — address, phone, avatar, $ invoiced, 1 CRM opportunity |
| **CRM lead** “Website inquiry from Jane” | Composer/draft/routing targets on a second document type |
| **CC partner** | Visible copy recipient in composer shots |
| **Inbound email on Jane’s chatter** | Subject + plain-text body (no raw HTML tags visible); triggers action-menu shots |
| **2–3 composer drafts** | Discuss → My Drafts list + draft picker in composer |
| **4+ schedule presets** | Admin list + Send Later dialog |
| **2+ Email From addresses** | Support + Sales on Mailpit server |
| **1+ Email From rule** | e.g. sales orders → Sales address |
| **1–2 lost messages** | Lost Messages app queue with From/Subject/body/attachments |
| **1 posted customer invoice** | Accounting bridge wizard |
| **Edited message + history** | “(edited)” marker for message_edit shots |

Extend `seed_screenshot_env.py` when the approved shot plan needs more (cite wizard sources, forward thread, private messages, etc.). Document new seed steps in the script header.

## Per-shot data rules

- **List views:** at least **2–3 rows** with every visible column meaningfully filled (no empty Subject/Document/Recipients columns).
- **Forms:** open a **specific record** from the story above — never a blank “New” form unless the shot sells creation UX.
- **Modals/wizards:** the **trigger must be visible** — e.g. attachment reminder shows the **full composer behind** with body text mentioning “attached”; routing wizard shows the **lost message or chatter email** it applies to.
- **Chatter shots:** must show **suite-specific UI** (action menu, extra details, quote composer, private checkbox) — a generic contact form with only standard Send message/Log note is **not** a suite screenshot.
- **Settings shots:** every toggle ON that the product sells; sample text in regex/header fields; link buttons (Scheduled Send Options, Lost Messages) visible.

Re-run seed after changing seed logic; `-u <module>` when JS/XML assets changed.

# Web assets & app icons

Broken icons make listings look unfinished. Treat asset loading as part of demo readiness.

## Install & warmup

- Include **`contacts`** (and every app whose icon appears in the shot) in `SCREENSHOT_MODULES` / stack install list.
- After login, **warm up** before the first capture: open `/web`, `/odoo/contacts`, `/odoo/discuss` (or CRM/Sales as needed), wait for `.o_main_navbar`, run `document.fonts.ready`, open the **app switcher dropdown once** to force menu icon fetches.
- Chrome: do **not** pass `--disable-gpu`; use `--font-render-hinting=medium` (see `capture_suite_screenshots.py`).

## Verification (block capture if failed)

Before the capture loop, confirm:

- Home-menu button shows **`oi-apps`** (or app brand icon), not an empty/broken glyph.
- App switcher dropdown lists **Contacts, CRM, Discuss, …** with **module icons**, not the generic multicolour wireframe cube for every app.
- No screenshot shows `/web/static/img/default_icon_app.png` as the primary app tile when a real module icon exists.
- Systray icons (Discuss, Activities, user avatar) render.

Log network 404s on `web/static/lib/odoo_ui_icons/` or module icon assets and fix before capturing.

# What every screenshot must illustrate

Each `module.pic` sells **one capability** from the prepublishment’s `module.feature` rows. Before capture, write down:

- **Feature ID** (faOtools `module.feature`) this PNG supports
- **User action** visible in the frame (what did Olivia click to get here?)
- **Proof data** (which seeded record/text proves the feature is active?)

### Invalid shots (reject & re-seed/re-capture)

- Generic Odoo chrome with **no suite widget, action, or setting** in frame
- **Empty** list/form views or placeholder-only fields (“e.g. Sales Director” everywhere)
- Modal **orphaned** from its trigger (e.g. attachment warning with no composer/body context)
- **Wrong app icon** / wireframe cube in navbar when marketing a multi-app suite
- Dependency feature shown **without** suite context when the listing sells the bundle (prefer unified Messaging Suite settings + in-context chatter/composer)

### Framing

- **Width: always exactly 1130px.** Crop or resize the raw capture to 1130px wide before upload.
- Keep **navbar + breadcrumbs** when they anchor the app/context; crop tight only when the dialog itself is self-explanatory **and** trigger context remains visible (stacked modals, composer behind confirm).
- Prefer **one hero control** per shot; avoid clutter, debug tooltips, and unrelated admin menus.
- A scrollbar at the edge of the frame (the far right or the bottom) is hidden before capture or cropped off, above all in a cropped fragment. Hide only that element's scrollbar (e.g. `.o_kanban_renderer::-webkit-scrollbar{display:none}`), never every scrollbar on the page. A scrollbar inside the frame, such as a side panel's in the middle of the screen, stays.
- No neighbouring element in the frame, above all a partly cut one: an edge of the next panel, a border line, a sliver of the next row or card, half a button. Crop to the element's own box, or move the crop edge into empty space, wherever possible. Check every edge of the saved PNG for such a strip before upload.

# Credentials in a frame

- Blur or mask a credential (secret, password, token, key, ID of an account) only when it is not one-off: a real account, our production apps, a key that stays valid.
- Credentials of one-off apps and accounts made for the recording and deleted afterwards stay as they are. Do not mask them and do not crop the frame to hide them.
- When it is unclear whether a credential is one-off, ask the owner before you mask or crop. Same rule for video frames (KnowSystem 2143).

# Replacing an image that is already in a page

- Writing new `datas` on the same `ir.attachment` keeps its src `/web/image/<id>-<hash>/<name>`. The hash is the old file's `checksum[:8]`, and Odoo serves that URL `immutable` for a year. Browsers then show the old picture, distorted to the new size (Cloud Storage 20.0 docs, 2026-12-04).
- After the write, set the hash in every src of that attachment (article body, `description` and `description_arch` alike) to the new `checksum[:8]`. Read the checksum back from the attachment.
- Check: fetch each src logged out; the file's sha1 starts with the hash in its URL.
- A reshoot keeps the accepted composition: same width, same context (navbar, folder tree with demo files, a menu over the full screen). Change only what the reshoot was for. Report each frame as before > after, with the check.

# Coverage requirements (suite / bundle modules)

For **bundle products** (e.g. `email_suite`), screenshot coverage must match **every named feature section** on the prepublishment, not a handful of easy composer panels.

Workflow:

1. Read prepublishment `module.description.feature_ids` via faOtools MCP (`name`, `subheader`, `sequence`).
2. Read existing `module.pic` rows and sibling published versions (same or better coverage).
3. Build a **shot plan table** (feature → PNG → name → alt_name → seed prerequisites) and get alignment before capture.
4. **Minimum:** at least **one strong screenshot per feature section**, plus native suite-only surfaces not covered by dependency duplicates.
5. **Dependency reuse:** duplicate published dependency PNGs only when quality is good **and** `alt_name`/feature mapping still fits; otherwise **re-capture** on the enterprise stand with proper icons and data.
6. Link each new `module.pic` to a `feature_id` when the feature section exists.

Standalone modules (`odoo_email_from`, `email_suite_accounting`): cover each major settings/list/wizard surface described in their own prepublishments.

# Chrome, menus and demo user

- Log in as **Olivia Chen** (`olivia.chen@example.com` / `demo`).
- Keep Odoo chrome visible unless the shot is intentionally detail-only **and** context is still obvious from `alt_name`.
- Disable tours for the demo user.

# Legends (caption overlay)

**Capture clean UI PNGs by default** — never burn legends inside the Selenium capture loop.

Apply legends when the screenshot sells a **non-obvious control** (CC/BCC tags, Route action, Send private checkbox). Skip when the titled dialog or settings block is self-explanatory.

When legends are used, follow copy/style/pipeline rules in the sections below (unchanged intent):

## Copy style

- Outcome / action captions (*what happens*), not field labels or help-tooltips.
- Center-align text in the bubble body; color `#017e84`, Ubuntu Italic 24px.
- Match `module.pic.alt_name` intent when uploading.

## Visual assets (`support/module_descriptor/static/AppsScreenshots/`)

- Bubbles: `Legends/{corner}-{long|short}.png`; point at the **value** (tag/chip/button), not the whole row.
- No highlight borders; no extra connector lines.

## Pipeline

1. Capture clean PNG (exactly 1130px wide) + `.boxes.json` sidecar where legends may apply.
2. Run `apply_screenshot_legends.py` only when the legend meets all copy/anchor rules.
3. Upload legended PNG when it genuinely helps; otherwise upload the clean capture.

# Reusing dependency screenshots

For dependency modules sold separately (`mail_manual_routing`, `internal_thread`, `message_citing`, `message_edit`, `odoo_email_from`):

- Read their published `module.pic` rows via faOtools MCP.
- **Duplicate** PNG bytes into new attachments on the suite prepublishment — never reparent existing dependency attachments.
- Reuse `alt_name` intent when the same angle is still accurate.
- **Re-capture** when dependency duplicates are low quality (broken icons, empty data, wrong framing) even if bytes exist on an older listing.

# Version coverage (same or better than sibling releases)

Compare adjacent published descriptions (e.g. 18.0 vs 19.0): match or exceed screenshot count, feature angles, and caption intent. Do not drop a published angle without reason.

# `name` and `alt_name`

Every `module.pic` has a clear `name` and a clear `alt_name`. Both are required. Neither is empty, a file name, or a copy of the other.

- **`name`** — title: what the buyer sees or gets.
- **`alt_name`** — what the image shows.

# QA checklist (every PNG before upload)

Reject and fix if any check fails:

| Check | Pass criteria |
|-------|----------------|
| Icons | Real app/module icons in navbar/app menu; no wireframe cube grid |
| Data | Seeded story visible; list ≥2 rows; no empty “hero” fields |
| Feature | Suite-specific control/action/setting clearly visible |
| Context | Modals/wizards show what triggered them |
| User | Olivia Chen (not Administrator) |
| Size | Always exactly 1130px wide |
| Titles | `name` (what the buyer gets) and `alt_name` (what is shown): both filled; not a filename; not copies of each other |
| Serie | Captured on this serie's stand; its attachment is used by no `module.pic` of another serie (frames without the Odoo interface excepted) |

# Translations (hard gate) — titles and alts, not the PNG

Screenshot **files** stay English. **`module.pic.name` and `alt_name` are translated.**

Replacing or adding shots is **not** done when the PNG is on the page. Same job:

1. Rewrite TM `confs[].pics` / `features[].pics` / top-level `pics` to the **new** English `name` and `alt_name` (drop the old titles). A guideline shot is only reachable under `confs[].pics`.
2. Translate both fields for every shipped language (`17-translations`).
3. The live apply (KnowSystem article 2139, skill `17-translations` **Live apply**) **must include `pics`**. Omitting them, or applying the old pic YAML, leaves `/<lang>/` captions in English. MCP cannot run that apply.
4. `action_apply_prepublishment` only re-applies YAML already on the Functional container — new local TM still needs the live apply.
5. Prove it: live `module.pic.name` **and** `alt_name` equal the TM translation in each shipped language. "Differs from English" passes on an old title's translation.

Incident 2026-09-01: Google Drive guideline body was translated; titles such as `Open the Google Auth Platform` stayed English because TM still had the old console titles and the loader apply omitted `pics`.

# Upload

The agent uploads the QA-passed PNGs itself (`21-faotools-mcp`). Never hand them to the owner to attach. Upload steps are KnowSystem article 2140, read through MCP as in `21-faotools-mcp`. Then create `module.pic` on the prepublication with `attachment_id`, `name`, `alt_name`, `sequence`, and `description_id` + `feature_id` for a feature shot or `conf_id` for a guideline shot (KnowSystem article 2138).
