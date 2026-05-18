---
name: update-sempy-labs
description: Guide for pulling the latest version of the semantic-link-labs library from GitHub into the local workspace copy, including refreshing the codebase instruction inventory. Use this when you need to update the local `semantic-link-labs/` directory to the newest source. This skill includes both the Git pull and automatic refresh of `.github/instructions/sempy-labs-codebase.instructions.md`.
---

# Update the Local semantic-link-labs Copy from GitHub

The workspace contains a local clone of [microsoft/semantic-link-labs](https://github.com/microsoft/semantic-link-labs) at `semantic-link-labs/`. This skill keeps that copy up to date with the upstream `main` branch **and automatically refreshes the codebase instruction inventory**.

---

## When to Use This Skill

Use this skill when:
- You need the latest API additions before implementing a new feature
- The `sempy-labs-codebase.instructions.md` inventory may be stale
- A user references a function that does not appear in the current source
- You are starting a new development session and want a fresh baseline

---

## Step 1: Verify the Remote

Confirm the local clone points to the correct upstream repository:

```powershell
git -C "semantic-link-labs" remote -v
```

Expected output:
```
origin  https://github.com/microsoft/semantic-link-labs (fetch)
origin  https://github.com/microsoft/semantic-link-labs (push)
```

If the remote is missing or wrong, re-add it:

```powershell
git -C "semantic-link-labs" remote add origin https://github.com/microsoft/semantic-link-labs
```

---

## Step 2: Check Current State

See how far behind the local copy is before pulling:

```powershell
git -C "semantic-link-labs" fetch origin
git -C "semantic-link-labs" log --oneline HEAD..origin/main | Select-Object -First 10
```

---

## Step 3: Pull the Latest Changes

Fast-forward the local branch to the latest `main`:

```powershell
git -C "semantic-link-labs" pull origin main
```

**If there are local uncommitted changes that would conflict**, stash them first:

```powershell
git -C "semantic-link-labs" stash
git -C "semantic-link-labs" pull origin main
git -C "semantic-link-labs" stash pop
```

**If you want a clean reset to exactly match the remote** (discards any local changes):

```powershell
git -C "semantic-link-labs" fetch origin
git -C "semantic-link-labs" reset --hard origin/main
```

> ⚠️ `reset --hard` is destructive — only use it when you have no local changes worth keeping.

---

## Step 4: Review What Changed

After pulling, check which Python files were added or modified:

```powershell
git -C "semantic-link-labs" diff --name-only HEAD~1 HEAD -- "src/sempy_labs/**/*.py"
```

Pay attention to:
- **New `.py` files** → new modules or subpackages that need to be added to the codebase instructions
- **Changes to `__init__.py`** → new public exports
- **Changes to `_helper_functions.py`** → updated utility patterns

---

## Step 5: Audit Which Files Changed

Check which Python files under `semantic-link-labs/src/sempy_labs/` are new or modified since the last instructions update:

```bash
git -C semantic-link-labs diff --name-only HEAD~1 HEAD -- 'src/sempy_labs/**/*.py'
```

Or, for a full rebuild, list all `.py` files:

```bash
find semantic-link-labs/src/sempy_labs -name "*.py" | sort
```

Key directories to scan:

```
src/sempy_labs/
├── *.py                 # top-level modules (prefixed with _)
├── admin/
├── apache_airflow_job/
├── connection/
├── data_pipeline/
├── dataflow/
├── daxlib/
├── deployment_pipeline/
├── directlake/
├── environment/
├── eventhouse/
├── eventstream/
├── gateway/
├── git/
├── graph/
├── graph_model/
├── graphql/
├── key_vault/
├── kql_dashboard/
├── kql_database/
├── kql_queryset/
├── lakehouse/
├── migration/
├── mirrored_database/
├── ml_model/
├── notebook/
├── report/
├── semantic_model/
├── spark/
├── sql_database/
├── tom/
├── warehouse/
└── workspace/
```

---

## Step 6: Extract Public Function Signatures

For each `.py` file, extract every function definition using this format:

```
- `function_name(param1: type, param2: type = default, ...) -> return_type` — First sentence of docstring (or blank if none).
```

**Extraction rules:**
- Include ALL `def` functions (both public and private starting with `_`) — the existing file includes private helpers too.
- For class methods include the method name only (no `self`).
- Truncate long parameter lists with `...` if they exceed ~120 characters.
- Use the **first sentence** of the docstring only (up to the first `.` or newline).
- If there is no docstring, leave the description blank.
- Skip `@property` decorators (list the getter name only if useful).

---

## Step 7: Write the Instructions File

The file header **must** be exactly:

```markdown
---
applyTo: "**"
---

# sempy_labs Codebase Reference

Auto-generated inventory of all public functions in `semantic-link-labs/src/sempy_labs`.
Use this as a quick reference so you do not need to re-scan the source.
```

Then append module sections in the same order as the existing file:

1. Top-level modules (`_a_lib_info.py`, `_ai.py`, ... `_workspaces.py`) — alphabetically
2. Submodule directories (`admin/`, `apache_airflow_job/`, ...) — alphabetically, each file as its own `###` section

**Section header format:**

```markdown
### `filename.py`
- `function_name(...)` — Description.
```

For submodule files:

```markdown
### `admin/_activities.py`
- `list_activity_events(...)` — Shows a list of audit activity events.
```

---

## Step 8: Validate and Complete

After writing or updating the file, confirm:

- [ ] Frontmatter `applyTo: "**"` is present and correct
- [ ] Header text matches exactly: `# sempy_labs Codebase Reference`
- [ ] Every new/changed function appears in the correct `###` section
- [ ] No duplicate `###` section headers
- [ ] File ends with a newline
- [ ] At minimum one entry per major submodule: `admin/`, `directlake/`, `lakehouse/`, `report/`, `tom/`

**Completion rule:** `update-sempy-labs` is not complete until `.github/instructions/sempy-labs-codebase.instructions.md` has been refreshed and validated.

---

## Quick Reference

| Goal | Command |
|---|---|
| Check remote URL | `git -C "semantic-link-labs" remote -v` |
| See pending commits | `git -C "semantic-link-labs" log --oneline HEAD..origin/main` |
| Standard pull | `git -C "semantic-link-labs" pull origin main` |
| Hard reset to remote | `git -C "semantic-link-labs" fetch origin && git -C "semantic-link-labs" reset --hard origin/main` |
| Show changed Python files | `git -C "semantic-link-labs" diff --name-only HEAD~1 HEAD -- "src/sempy_labs/**/*.py"` |
| Find all Python files | `find semantic-link-labs/src/sempy_labs -name "*.py" \| sort` |

---

## Workflow Summary

Complete this skill in order:

1. **Step 1-2** — Verify remote and check state
2. **Step 3** — Pull latest changes (or hard reset if needed)
3. **Step 4** — Review what changed
4. **Step 5-8** — Refresh the codebase instructions inventory
5. **Validate** — Confirm `.github/instructions/sempy-labs-codebase.instructions.md` is up-to-date

All steps must be completed in a single workflow session. Do not treat the refresh (Steps 5-8) as optional follow-up work.
