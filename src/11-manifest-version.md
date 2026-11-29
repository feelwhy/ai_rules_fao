---
id: 11-manifest-version
description: Bump the tools manifest version with a release; otherwise leave it
apply: always
---

# Manifest Version

- A fix that ships in a release bumps the last number of `version` in each serie's `tools` `__manifest__.py`, together with that release's `exact_version`, unless the owner explicitly says not to (`33-faotools-release`). Do not invent an extra number. That bump is not a rule break (ticket 10716, `cloud_base`, 2026-11-29).
- With no release and no explicit request, do not touch `version`. Editing dependencies, assets, data, or metadata is not that request.
- **Port exception (19 → 20 only):** during the saas-19.4 stand-in (`Gx.3`), drop the
  serie prefix (`19.0.1.3.33` → `1.3.33`) so `check_version` does not set
  `installable=False` on `saas~19.4`. At `Fx` / phase 8, on real 20.0, write
  `20.0.` + that same tail. Do not invent a fourth number. See `ai_rules`
  `22-migrate-v19-to-v20` **Manifest version**.
- `odoo-apps-addons` stays read-only (`02-repo-boundaries`). Do not edit its `__manifest__.py`. The release still bumps `exact_version` on faotools.com.
