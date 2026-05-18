---
applyTo: "**"
---

# Semantic Link Labs Development Agent Instructions

This document provides comprehensive instructions for AI agents and developers working on the Semantic Link Labs (sempy_labs) codebase — an open-source Python library that extends capabilities of Semantic Link for Microsoft Fabric notebooks.

---

## Project Overview

**Semantic Link Labs** is a community-driven extension library for Microsoft Fabric notebooks providing:

- Semantic models (datasets) management, analysis, and migration
- Workspaces and Fabric/Power BI operations
- Lakehouses management and shortcuts
- Reports analysis, rebinding, and Best Practice Analysis
- Capacities management and migration
- TOM (Tabular Object Model) wrapper for semantic model manipulation
- Admin APIs for tenant-level operations
- Migration tools for capacity and model migrations

### Key Dependency

The library depends on `semantic-link-sempy>=0.14.1` and uses only **public APIs**:
- `FabricRestClient` for HTTP REST API calls
- `create_tom_server` for TOM connections
- Standard Fabric context functions

**Important**: Only use public APIs from `sempy` as documented at: https://learn.microsoft.com/en-us/python/api/semantic-link-sempy/sempy.fabric

---

## Core Development Principles

1. **USE SKILLS PROACTIVELY** — Before starting ANY task, check the Skills Reference section and read relevant SKILL.md files. Skills contain domain-specific patterns, fixtures, and best practices.

2. **Break down complexity** — Decompose large tasks into smaller subtasks. Use `planning-with-files` skill for complex work.

3. **Understand before coding** — Fully understand requirements, context, and constraints before writing code.

4. **Clarify, don't assume** — Ask for specifics rather than making assumptions about requirements.

5. **Backward compatibility** — ALWAYS maintain backward compatibility for existing functions.

6. **Minimal changes** — Do NOT change existing code unless strongly necessary.

7. **Follow existing patterns** — Match the coding style and patterns already in the codebase.

8. **Document everything** — Every public function must have complete docstrings.

---

## Source Code Layout

Main source: `src/sempy_labs/`

| Path | Description |
|------|-------------|
| `__init__.py` | Main module exports |
| `_helper_functions.py` | Shared utility functions (2800+ lines) |
| `_authentication.py` | Service Principal authentication |
| `_utils.py` | Item type mappings and constants |
| `_icons.py` | Icons, emojis, UI constants |

### Core Submodules

| Submodule | Purpose |
|-----------|---------|
| `tom/` | TOM (Tabular Object Model) wrapper |
| `admin/` | Admin API functions |
| `report/` | Report operations (BPA, rebind, export) |
| `lakehouse/` | Lakehouse operations (shortcuts, tables, schemas) |
| `directlake/` | Direct Lake model management |
| `migration/` | Model and capacity migration tools |

---

## Python Coding Standards

### Naming and Type Annotations

- Use descriptive, meaningful names for all symbols
- Include type hints for all function parameters and return values
- Use `Union[str, UUID]` for parameters accepting both name and ID
- Use `Optional[T]` for nullable types

### Function Design

- Write clear docstrings using numpydoc style
- Break down complex functions into smaller helpers
- Follow Single Responsibility Principle
- Handle edge cases explicitly with clear exception handling

### Code Clarity

- ALWAYS prioritize readability over cleverness
- Document design decisions explaining *why*, not just *what*
- Write concise, efficient, idiomatic Python code
- Use 4 spaces for indentation (no tabs)
- Maximum line length: 200 characters
- Use LF (Unix-style) line endings

### Hook-Reinforced Standards

**Pre-Check Hook (code-generated events only)**:
- Automatically runs BEFORE code generation starts (not on every prompt)
- Implements a 3-step sequential analysis workflow:
  1. **Parse sempy-labs-codebase.instructions** — Search for existing functions that may solve your task
  2. **Search helper-functions SKILL** — Identify applicable utility patterns from `_helper_functions.py`
  3. **Use rest-api-patterns SKILL** — Apply best practices for REST API wrappers using `_base_api()`
- Returns structured guidance suggesting existing patterns to prefer
- Configured in `.github/hooks/function-precheck.json` and implemented in `.github/hooks/function_precheck_hook.py`

**Code Quality Hook (post-check)**:
- Automatically runs AFTER code generation completes
- Validates code style using black, flake8, and mypy
- Configured in `.github/skills/code-style/SKILL.md`

**Fabric Standards Hook**:
- Workspace hook `.github/hooks/fabric-standards.json` reinforces a focused subset of Fabric coding standards.

**Development Practices**:
- For Fabric notebooks, keep a minimal `%pip install ...` setup cell as the first code cell.
- For `src/sempy_labs` Python modules, prefer resolver helpers and `_base_api()` over raw `requests`/`urllib` calls.
- For public top-level functions in `src/sempy_labs`, keep the `@log` decorator in place.

### Public Function Conventions

All public functions MUST have the `@log` decorator:

```python
from sempy._utils._log import log

@log
def my_public_function(...):
    """..."""
```

### Function Naming Conventions

| Prefix | Use Case |
|--------|----------|
| `list_` | Retrieves a collection of items |
| `get_` | Retrieves a single item or property |
| `create_` | Creates a new resource |
| `update_` | Modifies an existing resource |
| `delete_` | Removes a resource |
| `resolve_` | Converts name to ID or vice versa |
| `run_` | Executes an analysis or process |

### Standard Parameters

Use these common patterns for consistency:

| Parameter | Type | Use Case |
|-----------|------|----------|
| `workspace` | `Optional[str \| UUID] = None` | Fabric workspace name or ID |
| `dataset` | `str \| UUID` | Semantic model name or ID |
| `lakehouse` | `Optional[str \| UUID] = None` | Lakehouse name or ID |

### Return Values

- ALWAYS return `pandas.DataFrame` for tabular data
- Use `_create_dataframe` helper to initialize empty DataFrames with proper column types
- Reference API documentation links in docstrings

### Service Principal Support

For functions supporting Service Principal authentication, add to docstring:

```python
Service Principal Authentication is supported (see `here <https://github.com/microsoft/semantic-link-labs/blob/main/notebooks/Service%20Principal.ipynb>`_ for examples).
```

---

## REST API Client Pattern

### Using `_base_api` Helper

The standard way to make REST API calls:

```python
from sempy_labs._helper_functions import _base_api

# Simple GET request (returns Response, call .json())
response = _base_api(
    request="/v1/workspaces/{workspace_id}/items/{item_id}",
    client="fabric_sp",
).json()

# POST with payload
response = _base_api(
    request="/v1/workspaces/{workspace_id}/items",
    method="post",
    payload={"displayName": name},
    status_codes=[201, 202],
    client="fabric_sp",
)

# With pagination (returns list[dict], no .json() needed)
responses = _base_api(
    request=url,
    uses_pagination=True,
    client="fabric_sp",
)

# Long-running operation (returns dict, no .json() needed)
result = _base_api(
    request=url,
    method="post",
    lro_return_json=True,
    client="fabric_sp",
)
```

### `_base_api` Return Types

| Parameters | Return Type | Usage |
|------------|-------------|-------|
| Default | `Response` | **Must call `.json()` to get dict** |
| `uses_pagination=True` | `list[dict]` | Iterate directly |
| `lro_return_json=True` | `dict` | Use directly |
| `lro_return_status_code=True` | `int` | HTTP status code |

### Client Types

| Client | Use Case |
|--------|----------|
| `fabric` | Standard Fabric API (default credentials) |
| `fabric_sp` | Fabric API with Service Principal support |
| `azure` | Azure Resource Manager API |
| `graph` | Microsoft Graph API |
| `onelake` | OneLake storage API |

---

## TOM Wrapper Usage

The TOM wrapper (`tom/`) provides Pythonic interface to Tabular Object Model:

```python
from sempy_labs.tom import connect_semantic_model

with connect_semantic_model(
    dataset="My Model",
    readonly=False,  # Set True for read-only
    workspace="My Workspace"
) as tom:
    # Access model objects
    for measure in tom.all_measures():
        print(measure.Name)

    # Modify model (requires readonly=False)
    tom.model.Tables["Sales"].Measures["Revenue"].Description = "Total"
    # Changes saved when context exits
```

### TOM Helper Methods

| Method | Returns |
|--------|---------|
| `all_columns()` | Iterator of all columns |
| `all_measures()` | Iterator of all measures |
| `all_tables()` | Access `model.Tables` |
| `all_partitions()` | Iterator of all partitions |
| `all_hierarchies()` | Iterator of all hierarchies |
| `all_calculation_items()` | Iterator of calculation items |

---

## Common Helper Functions

### Workspace/Item Resolution

```python
from sempy_labs._helper_functions import (
    resolve_workspace_id,
    resolve_workspace_name_and_id,
    resolve_dataset_id,
    resolve_dataset_name_and_id,
    resolve_item_id,
    resolve_item_name,
)
```

### DataFrame Utilities

```python
from sempy_labs._helper_functions import (
    _create_dataframe,              # Create empty DataFrame with typed columns
    _update_dataframe_datatypes,    # Update column types
)
```

### Icons and Messages

```python
import sempy_labs._icons as icons

print(f"{icons.green_dot} Success message")
print(f"{icons.red_dot} Error message")
print(f"{icons.warning} Warning message")
```

---

## Documentation Standards

### Docstring Format (numpydoc style)

Required sections for all public functions:

1. **Short description** — One-line summary
2. **Long description** — Extended explanation (optional)
3. **Parameters** — Each parameter with type and default
4. **Returns** — Return value type and description
5. **Raises** — Exceptions (if applicable)

### Parameter Documentation

```python
Parameters
----------
item_type : str, default=None
    Filter by item type. If None, returns all item types.
workspace : str | uuid.UUID, default=None
    The Fabric workspace name or ID.
    Defaults to None which resolves to the workspace of the attached lakehouse
    or if no lakehouse attached, resolves to the workspace of the notebook.
```

### API Reference in Docstrings

Always include link to REST API:

```python
"""
This is a wrapper function for the following API: `Items - List Items <https://learn.microsoft.com/rest/api/fabric/core/items/list-items>`_.
"""
```

---

## Adding New Functions

### Step 1: Choose the Right Module

| Function Type | Location |
|--------------|----------|
| General workspace/item operations | `_helper_functions.py` or dedicated `_*.py` |
| Admin operations | `admin/` submodule |
| Report operations | `report/` submodule |
| Lakehouse operations | `lakehouse/` submodule |
| Direct Lake operations | `directlake/` submodule |
| TOM operations | `tom/_model.py` |

### Step 2: Implement the Function

Follow all coding standards and patterns described above.

### Step 3: Export the Function

Add to the module's `__init__.py`:

```python
from ._my_module import my_new_function

__all__ = [
    ...,
    "my_new_function",
]
```

### Step 4: Add to Main Package

For top-level functions, add to `src/sempy_labs/__init__.py`

### Step 5: Write Tests

Create unit tests in `tests/test_*_functions.py`

---

## Testing

### Test Framework

- **Framework**: pytest
- **Location**: `tests/` directory
- **Config**: `pyproject.toml`

### Running Tests

```bash
# Run all tests
pytest -s tests/

# Run specific test
pytest -s tests/ -k test_name
```

### Writing Tests

Minimal but effective test structure:

```python
def test_my_function():
    """Test my_function basic behavior."""
    from sempy_labs import my_function

    result = my_function(input_value)

    assert isinstance(result, pd.DataFrame)
    assert not result.empty
```

---

## Pre-Commit Checklist

Before committing, run these checks:

```bash
# 1. Format code
black src/sempy_labs tests

# 2. Check style violations
flake8 src/sempy_labs tests

# 3. Verify type correctness
mypy src/sempy_labs

# 4. Run relevant tests
pytest -s tests/ -k <test_pattern>

# 5. Build documentation (if functions added/modified)
cd docs && sphinx-apidoc -f -o source ../src/sempy_labs/ && make html && cd ..
```

**Verify before committing:**
- [ ] All new public functions have `@log` decorator
- [ ] Docstrings follow numpydoc style with all required sections
- [ ] API reference links included in docstrings (for API wrappers)
- [ ] Functions exported in appropriate `__init__.py`
- [ ] Tests pass locally

---

## Quick Commands

| Task | Command |
|------|---------|
| Install package in dev mode | `pip install -e .` |
| Run all tests | `pytest -s tests/` |
| Run specific test | `pytest -s tests/ -k test_name` |
| Build docs locally | `cd docs && make html` |
| Format code with black | `black src/sempy_labs tests` |

---

## Important Files

| File | Purpose |
|------|---------|
| `pyproject.toml` | Package configuration and dependencies |
| `environment.yml` | Conda environment for development |
| `.readthedocs.yaml` | ReadTheDocs build configuration |
| `.github/workflows/build.yaml` | CI/CD pipeline |
| `src/sempy_labs/__init__.py` | Main package exports |
| `src/sempy_labs/_helper_functions.py` | Shared utilities |
| `semantic-link-labs/AGENTS.md` | Full development guide (this file) |

---

## Skills Reference

**CRITICAL: ALWAYS USE SKILLS** — Skills are mandatory reading before starting ANY task. They contain established patterns, workflows, common pitfalls, and templates validated by developers.

**Before writing code:**
1. Identify which skills apply to your task
2. Read the full SKILL.md content
3. Follow the patterns and use helpers defined in the skill

### Development Skills

| Skill | Purpose | When to Use |
|-------|---------|------------|
| **Add Function** | Adding new API wrapper functions | Before implementing new functions |
| **REST API Patterns** | Implementing REST API wrappers with `_base_api` | For API wrapper implementations |
| **TOM Operations** | Working with TOM wrapper | For semantic model manipulation |
| **Direct Lake** | Direct Lake model operations and migration | For Direct Lake-related tasks |

### Testing & Quality

| Skill | Purpose | When to Use |
|-------|---------|------------|
| **Run Tests** | Running pytest tests locally | Before committing |
| **Write Tests** | Writing unit tests with pytest | When adding new functions |
| **Code Style** | Linting, formatting, type checking | During development |
| **Build Docs** | Building and validating Sphinx documentation | When modifying docstrings/adding functions |

### Planning & Task Management

| Skill | Purpose | When to Use |
|-------|---------|------------|
| **Planning with Files** | File-based planning for complex tasks | For multi-step implementations |

### External Resources & Review

| Skill | Purpose | When to Use |
|-------|---------|------------|
| **GitHub Repo Explore** | Search external repositories for reference implementations | When researching patterns |
| **PR Review Comments** | Posting inline PR review comments | During code review |

---

## External Resources

| Resource | URL |
|----------|-----|
| Documentation | https://semantic-link-labs.readthedocs.io/ |
| GitHub Repository | https://github.com/microsoft/semantic-link-labs |
| GitHub Wiki | https://github.com/microsoft/semantic-link-labs/wiki |
| Fabric REST API | https://learn.microsoft.com/rest/api/fabric/ |
| Power BI REST API | https://learn.microsoft.com/rest/api/power-bi/ |
| Semantic Link API | https://learn.microsoft.com/en-us/python/api/semantic-link-sempy/sempy.fabric |

---

## Common Pitfalls to Avoid

- ❌ Skipping skills before coding — **Always read relevant skills first**
- ❌ Forgetting `@log` decorator on public functions
- ❌ Incomplete docstrings missing Parameters/Returns sections
- ❌ Calling `.json()` on paginated or LRO responses
- ❌ Not exporting functions in `__init__.py`
- ❌ Type annotations missing on parameters/returns
- ❌ Changing existing code unnecessarily
- ❌ Not maintaining backward compatibility
- ❌ Tests missing for new functions
- ❌ Using private `sempy` APIs instead of public ones

---

## Contact & Support

For questions or issues:
- Check the [GitHub Wiki](https://github.com/microsoft/semantic-link-labs/wiki)
- Review existing [GitHub Issues](https://github.com/microsoft/semantic-link-labs/issues)
- Refer to [Code Examples](https://github.com/microsoft/semantic-link-labs/wiki/Code-Examples)
