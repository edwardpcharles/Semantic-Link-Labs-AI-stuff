---
name: helper-functions
description: Guide for using the built-in helper utilities in `_helper_functions.py`. Use this when writing new sempy_labs functions to avoid re-implementing common patterns for resolving IDs, making API calls, and handling pagination.
---

# Helper Functions Reference

`src/sempy_labs/_helper_functions.py` contains all shared utilities used throughout the library.
Before writing new code, check whether a helper already exists for what you need.

---

## When to Use This Skill

Manually use when you need to:
- Resolve a workspace, dataset, lakehouse, or item name ↔ ID
- Make an authenticated REST API call (`_base_api`)
- Handle long-running operations (`lro`)
- Handle paginated API responses (`pagination`)
- Build an `abfss://` path for OneLake
- Encode/decode Base64 payloads
- Print success messages consistently

---

## Resolve Name ↔ ID

Always use the resolver helpers instead of raw API calls. They handle both string names and UUIDs.

| Function | Returns | Notes |
|---|---|---|
| `resolve_workspace_name_and_id(workspace)` | `(name, id)` | `workspace=None` → current workspace |
| `resolve_workspace_id(workspace)` | `UUID` | |
| `resolve_workspace_name(workspace_id)` | `str` | |
| `resolve_dataset_name_and_id(dataset, workspace)` | `(name, UUID)` | |
| `resolve_dataset_id(dataset, workspace)` | `UUID` | |
| `resolve_dataset_name(dataset_id, workspace)` | `str` | |
| `resolve_lakehouse_name_and_id(lakehouse, workspace)` | `(name, UUID)` | |
| `resolve_lakehouse_id(lakehouse, workspace)` | `UUID` | |
| `resolve_lakehouse_name(lakehouse_id, workspace)` | `str` | |
| `resolve_item_name_and_id(item, type, workspace)` | `(name, UUID)` | generic for any Fabric item type |
| `resolve_item_id(item, type, workspace)` | `UUID` | |
| `resolve_report_id(report, workspace)` | `UUID` | |
| `resolve_report_name(report_id, workspace)` | `str` | |
| `resolve_dataset_from_report(report, workspace)` | `(dataset_id, dataset_name, ws_id, ws_name)` | |
| `resolve_capacity_name(capacity_id)` | `str` | |
| `resolve_capacity_id(capacity)` | `UUID` | |
| `resolve_workspace_capacity(workspace)` | `(UUID, str)` | capacity_id, capacity_name |
| `resolve_notebook_id(notebook, workspace)` | `UUID` | |
| `resolve_environment_id(environment, workspace)` | `UUID` | |
| `resolve_warehouse_id(warehouse, workspace)` | `UUID` | |

### Pattern

```python
from sempy_labs._helper_functions import resolve_workspace_name_and_id, resolve_dataset_name_and_id

workspace_name, workspace_id = resolve_workspace_name_and_id(workspace)
dataset_name, dataset_id = resolve_dataset_name_and_id(dataset, workspace)
```

---

## Making API Calls — `_base_api`

Use `_base_api` for all REST API calls. It handles authentication, error handling, and response parsing.

```python
from sempy_labs._helper_functions import _base_api

# GET request (default)
response = _base_api(request="v1/workspaces/{workspace_id}/items")

# POST request
response = _base_api(
    request="v1/workspaces/{workspace_id}/items",
    method="post",
    payload={"displayName": "My Item", "type": "Lakehouse"},
    status_codes=[200, 201],
)

# DELETE (no response body expected)
_base_api(
    request=f"v1/workspaces/{workspace_id}/items/{item_id}",
    method="delete",
    status_codes=200,
)

# Paginated GET
response = _base_api(
    request="v1/workspaces/{workspace_id}/items",
    uses_pagination=True,
)
```

**Parameters:**

| Param | Default | Description |
|---|---|---|
| `request` | required | URL path (without base URL) |
| `client` | `"fabric"` | `"fabric"` or `"powerbi"` |
| `method` | `"get"` | `"get"`, `"post"`, `"put"`, `"patch"`, `"delete"` |
| `payload` | `None` | Dict for request body |
| `status_codes` | `200` | Expected success status code(s) |
| `uses_pagination` | `False` | Set `True` when response has `continuationToken` |
| `lro_return_json` | `False` | Return JSON from LRO response |
| `lro_return_status_code` | `False` | Return HTTP status code from LRO |
| `lro_return_df` | `False` | Return DataFrame from LRO |
| `headers` | `None` | Extra HTTP headers |

---

## Long-Running Operations — `lro`

For operations that return HTTP 202 Accepted with a polling URL:

```python
from sempy_labs._helper_functions import lro

response = client.post(url, json=payload)
result = lro(client, response, status_codes=[200, 202], sleep_time=1)
```

`_base_api` handles this automatically when the API returns 202. Only call `lro` directly for custom client calls.

---

## Pagination — `pagination`

For APIs that return `continuationToken` / `continuationUri` for paging:

```python
from sempy_labs._helper_functions import pagination

response = client.get(url)
items = pagination(client, response)  # returns list of all items across pages
```

Use `uses_pagination=True` in `_base_api` to apply this automatically.

---

## File / Path Helpers

```python
from sempy_labs._helper_functions import create_abfss_path

# Build abfss:// path to a delta table
path = create_abfss_path(
    lakehouse_id=lakehouse_id,
    lakehouse_workspace_id=workspace_id,
    delta_table_name="my_table",   # optional
    schema="dbo",                   # optional
)
# → "abfss://<workspace_id>@onelake.dfs.fabric.microsoft.com/<lakehouse_id>/Tables/dbo/my_table"
```

---

## Base64 Encode / Decode

```python
from sempy_labs._helper_functions import _conv_b64, _decode_b64

encoded = _conv_b64({"key": "value"})         # dict → base64 string
decoded = _decode_b64(encoded_string)          # base64 → decoded string/dict
```

Used for item definitions sent to the Fabric REST API.

---

## Item Definition Helpers

```python
from sempy_labs._helper_functions import get_item_definition, _add_part

# Retrieve a Fabric item's definition
definition = get_item_definition(item=item_id, type="Notebook", workspace=workspace)

# Add a definition part (used when building create/update payloads)
payload = {}
_add_part(payload, path="notebook-content.py", payload=encoded_content)
```

---

## Utility Helpers

```python
from sempy_labs._helper_functions import (
    format_dax_object_name,   # "'Table'[Column]" formatting
    create_relationship_name, # "Table[Col] → Table2[Col2]" names
    generate_guid,            # random UUID string
    generate_hex,             # random hex string (for report object IDs)
    convert_to_friendly_case, # "camelCase" → "Camel Case"
    _is_valid_uuid,           # validate UUID string
    _print_success,           # consistent success message printing
    file_exists,              # check file existence in lakehouse
)
```

### `_print_success`

```python
from sempy_labs._helper_functions import _print_success

_print_success(item_name="My Report", item_type="report", workspace_name=workspace_name)
# → prints: "The 'My Report' report has been created within the 'My Workspace' workspace."

_print_success(item_name="My Report", item_type="report", workspace_name=workspace_name, action="deleted")
```

---

## JSON Path Helpers

```python
from sempy_labs._helper_functions import get_jsonpath_value, set_json_value, remove_json_value

# Read a value using JSONPath notation
val = get_jsonpath_value(data=report_json, path="$.sections[0].displayName")

# Write a value (creates intermediate keys if missing)
set_json_value(payload=report_json, json_path="$.config.theme", json_value="default")

# Remove a key
remove_json_value(path="file.json", payload=report_json, json_path="$.config.oldKey")
```

---

## Checklist Before Writing New Code

- [ ] Does a `resolve_*` function already exist for the ID/name lookup you need?
- [ ] Are you using `_base_api` (not raw `requests` or `fabric.FabricRestClient`)?
- [ ] Does the endpoint paginate? Set `uses_pagination=True`.
- [ ] Does the endpoint return 202? Let `_base_api` handle the LRO automatically.
- [ ] Use `_print_success` for create/update/delete success messages.
- [ ] Use `generate_guid()` or `generate_hex()` when creating new report object IDs.
