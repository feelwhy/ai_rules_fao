---
id: 12-boolean-settings
description: Store and read config_parameter boolean settings as real Python booleans
apply: always
---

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
