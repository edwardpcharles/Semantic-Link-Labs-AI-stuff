---
name: create-widget
description: Guide for building any anywidget-based notebook UI — covers the full CSS/JS/Python architecture extracted from the perspective editor. Use this when you want to build a rich interactive notebook widget for any sempy_labs operation.
---

# Build an anywidget Notebook UI

Use this skill whenever you need a rich notebook widget that syncs state between Python and JavaScript. The patterns here are extracted from the production perspective editor in `semantic_model/_perspective_editor.py` and are generic enough to power any model operation widget.

---

## When to Use anywidget

- You need interactive UI in a notebook (dropdowns, trees, buttons, forms)
- You want Python callbacks to fire when the user interacts with the UI
- You need dark/light theme support, status banners, and dirty-state indicators
- You are adding a notebook editor in `semantic_model/`, `report/`, or anywhere else in sempy_labs

---

## Architecture Overview (4 Layers)

1. **Data loading** — Python collects all state the UI needs up front  
2. **Widget class** — `anywidget.AnyWidget` subclass with `traitlets` for sync  
3. **JavaScript** — `_esm` string: `render()` function builds DOM, wires events  
4. **Python observer** — `@observe("run")` handles actions, updates widget state  

---

## Layer 1 — CSS Template

Store the stylesheet in a module-level string `_WIDGET_CSS`. Use a root class (e.g. `.wgt-root`) as a namespace to avoid leaking styles.

```css
/* ── Custom properties / light theme ── */
.wgt-root {
    --bg-solid:       #ffffff;
    --surface:        rgba(255, 255, 255, 0.85);
    --surface-2:      rgba(0, 0, 0, 0.025);
    --border:         rgba(0, 0, 0, 0.08);
    --border-strong:  rgba(0, 0, 0, 0.14);
    --text:           #1d1d1f;
    --text-secondary: #6e6e73;
    --accent:         #007AFF;
    --accent-hover:   #0a6cdb;
    --accent-soft:    rgba(0, 122, 255, 0.12);
    --orange:         #FF9500;
    --success:        #34c759;
    --danger:         #ff3b30;
    --radius:         14px;
    --radius-sm:      8px;

    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text",
                 "Helvetica Neue", Arial, sans-serif;
    font-size: 13px;
    color: var(--text);
    background: var(--bg-solid);
    border-radius: var(--radius);
    padding: 20px;
    max-width: 700px;
    margin: 0 auto;
    box-sizing: border-box;
}

/* ── Dark theme: automatic (prefers-color-scheme) ── */
@media (prefers-color-scheme: dark) {
    .wgt-root.wgt-auto {
        --bg-solid:       #1c1c1e;
        --surface:        rgba(44, 44, 46, 0.85);
        --surface-2:      rgba(255, 255, 255, 0.04);
        --border:         rgba(255, 255, 255, 0.08);
        --border-strong:  rgba(255, 255, 255, 0.14);
        --text:           #f5f5f7;
        --text-secondary: #98989d;
    }
}
/* ── Dark theme: forced via dark_mode=True ── */
.wgt-root.wgt-dark {
    --bg-solid:       #1c1c1e;
    --surface:        rgba(44, 44, 46, 0.85);
    --surface-2:      rgba(255, 255, 255, 0.04);
    --border:         rgba(255, 255, 255, 0.08);
    --border-strong:  rgba(255, 255, 255, 0.14);
    --text:           #f5f5f7;
    --text-secondary: #98989d;
}

/* ── Busy / loading state ── */
.wgt-root.wgt-busy { pointer-events: none; opacity: 0.6; }

/* ── Status banner ── */
.wgt-status          { display: none; padding: 8px 12px; border-radius: var(--radius-sm);
                       font-size: 12px; margin-top: 10px; }
.wgt-status.show     { display: block; }
.wgt-status.success  { background: rgba(52, 199, 89, 0.12); color: var(--success); }
.wgt-status.error    { background: rgba(255, 59, 48, 0.12); color: var(--danger); }
.wgt-status.info     { background: var(--accent-soft);      color: var(--accent); }

/* ── Dirty-state dot (pulsing orange) ── */
@keyframes wgt-pulse {
    0%, 100% { opacity: 1; } 50% { opacity: 0.4; }
}
.wgt-dirty {
    display: inline-block; width: 7px; height: 7px;
    border-radius: 50%; background: var(--orange);
    animation: wgt-pulse 1.6s ease-in-out infinite;
    margin-left: 5px; vertical-align: middle;
}

/* ── Button base ── */
.wgt-btn {
    display: inline-flex; align-items: center; gap: 4px;
    padding: 5px 12px; border-radius: 20px; border: none;
    font-size: 12px; font-weight: 500; cursor: pointer;
    transition: background 0.15s, opacity 0.15s;
}
.wgt-btn-primary  { background: var(--accent);   color: #fff; }
.wgt-btn-primary:hover  { background: var(--accent-hover); }
.wgt-btn-danger   { background: var(--danger);   color: #fff; }
.wgt-btn-ghost    { background: transparent; color: var(--text-secondary);
                    border: 1px solid var(--border-strong); }
.wgt-btn-ghost:hover { background: var(--surface-2); }
.wgt-btn:disabled { opacity: 0.45; cursor: not-allowed; }
```

---

## Layer 2 — JavaScript Template (`_esm`)

Store in a module-level string `_WIDGET_JS`. The module must export a default `{ render }` function.

```javascript
const _css = `/* inline CSS if needed, or leave empty and rely on _css attr */`;

function render({ model, el }) {
    // ── 1. Root element ──────────────────────────────────────────
    const root = document.createElement("div");
    root.className = "wgt-root";
    el.appendChild(root);

    // ── 2. Theme ─────────────────────────────────────────────────
    function applyTheme() {
        root.classList.remove("wgt-dark", "wgt-auto");
        const dm = model.get("dark_mode");
        if (dm === true)                        root.classList.add("wgt-dark");
        else if (dm === null || dm === undefined) root.classList.add("wgt-auto");
        // dm === false → no extra class → light theme
    }
    applyTheme();
    model.on("change:dark_mode", applyTheme);

    // ── 3. Status banner ─────────────────────────────────────────
    const status = document.createElement("div");
    status.className = "wgt-status";
    root.appendChild(status);

    function setStatus(message, kind) {
        if (!message) { status.classList.remove("show"); return; }
        status.className = `wgt-status show ${kind || "info"}`;
        status.textContent = message;
    }

    // ── 4. Busy helper ────────────────────────────────────────────
    function setBusy(b) { root.classList.toggle("wgt-busy", b); }

    // ── 5. HTML escape ────────────────────────────────────────────
    function escapeHtml(s) {
        return String(s)
            .replace(/&/g, "&amp;").replace(/</g, "&lt;")
            .replace(/>/g, "&gt;").replace(/"/g, "&quot;");
    }

    // ── 6. Send action to Python ──────────────────────────────────
    // Call this whenever the user triggers a server-side operation.
    function send(action) {
        setBusy(true);
        model.set("pending_action", action);          // arbitrary dict
        model.set("run", (model.get("run") || 0) + 1); // increment triggers observer
        model.save_changes();
    }

    // ── 7. React to Python response ───────────────────────────────
    model.on("change:status", () => {
        setBusy(false);
        const s = model.get("status") || {};
        setStatus(s.message, s.kind);
    });

    // ── 8. Build the UI ───────────────────────────────────────────
    // Example: a simple button that sends an action
    const btn = document.createElement("button");
    btn.className = "wgt-btn wgt-btn-primary";
    btn.textContent = "Run Action";
    btn.onclick = () => send({ action: "my_action", payload: "example" });
    root.appendChild(btn);

    // Re-render when model data changes
    model.on("change:data", () => {
        // update UI from model.get("data")
    });
}

export default { render };
```

---

## Layer 3 — Python Widget Class

```python
import anywidget
import traitlets

class _MyWidget(anywidget.AnyWidget):
    _esm = _WIDGET_JS   # JavaScript string defined above
    _css = _WIDGET_CSS  # CSS string defined above

    # ── Sync fields (visible to JS) ───────────────────────────────
    data            = traitlets.Dict({}).tag(sync=True)   # initial payload
    status          = traitlets.Dict({}).tag(sync=True)   # {message, kind}
    pending_action  = traitlets.Dict({}).tag(sync=True)   # set by JS, read by Python
    run             = traitlets.Int(0).tag(sync=True)     # JS increments to trigger Python
    dark_mode       = traitlets.Bool(False).tag(sync=True)
```

**Traitlet type reference:**

| Python type | Traitlet |
|---|---|
| dict | `traitlets.Dict({})` |
| list | `traitlets.List([])` |
| str | `traitlets.Unicode("")` |
| int | `traitlets.Int(0)` |
| bool | `traitlets.Bool(False)` |
| any | `traitlets.Any(None)` |

All synced fields need `.tag(sync=True)`.

---

## Layer 4 — Python Entry Point + Observer

```python
from typing import Optional
from uuid import UUID

def my_widget(
    dataset: str | UUID,
    workspace: Optional[str | UUID] = None,
    dark_mode: bool = False,
):
    """Opens an interactive notebook UI for <describe purpose>."""

    # ── Load initial data ─────────────────────────────────────────
    initial_data = _load_data(dataset, workspace)  # your helper

    # ── Instantiate ───────────────────────────────────────────────
    widget = _MyWidget(data=initial_data, dark_mode=dark_mode)

    # ── Observer: fires when JS increments `run` ──────────────────
    def _on_run(change):
        action_payload = dict(widget.pending_action or {})
        action = action_payload.get("action")
        if not action:
            return

        try:
            if action == "my_action":
                result = _do_something(action_payload)
                widget.data = result                            # refresh UI
                widget.status = {"message": "Done!", "kind": "success"}
            else:
                widget.status = {"message": f"Unknown action: {action}", "kind": "error"}
        except Exception as exc:
            widget.status = {"message": f"Error: {exc}", "kind": "error"}

    widget.observe(_on_run, names=["run"])

    # ── Display ───────────────────────────────────────────────────
    # Use display(), NOT return — avoids double-display in notebooks.
    display(widget)   # noqa: F821  (IPython built-in)
```

---

## Key Patterns & Gotchas

### Do NOT `return widget` from the entry point
Call `display(widget)` and return nothing. Returning the widget causes it to be displayed twice in Jupyter.

### Always increment `run` to trigger the observer
JS must set `pending_action` **then** increment `run`. Observing `pending_action` directly is unreliable because the dict value might not change between calls.

### Call `model.save_changes()` after every `model.set()`
Without `save_changes()`, changes made in JS are not flushed to Python.

### Keep a strong Python reference to the widget
`widget.observe(...)` holds a weak reference internally. Assigning `widget` to a local variable inside the function is enough because it is captured by the `_on_run` closure.

### Namespace your CSS
Use a unique root class (e.g. `.wgt-root`) on the outermost element and prefix all child selectors to avoid leaking into the notebook. The perspective editor uses `.slls-pe-`.

### Theme application order
- `dark_mode=False` → no extra class → light theme (default CSS vars)
- `dark_mode=True` → add `.wgt-dark`
- `dark_mode=None` → add `.wgt-auto` → follows `prefers-color-scheme`

---

## Implementation Checklist

- [ ] Define `_WIDGET_CSS` with custom properties, dark, busy, status, dirty, and button styles
- [ ] Define `_WIDGET_JS` with `render({ model, el })` default export
- [ ] Implement `send(action)` in JS: set `pending_action`, increment `run`, call `save_changes()`
- [ ] React to `change:status` in JS to show banners and clear busy state
- [ ] Subclass `anywidget.AnyWidget`; declare all synced fields with `.tag(sync=True)`
- [ ] Write entry-point function: load data → instantiate widget → `observe("run")` → `display(widget)`
- [ ] Observer reads `pending_action.action`, dispatches, sets `widget.status`
- [ ] Use `display()`, not `return`, to avoid double display
- [ ] Guard against missing `anywidget` import with a clear installation error

---

## Adapting to a New Operation

When building a widget for a new model operation (e.g. roles editor, measure editor):

1. **Identify the data shape** — what Python dict structure does the JS UI need?
2. **Decide the actions** — what strings will `pending_action.action` carry?
3. **Sketch the DOM** — header, main area, controls, status banner
4. **Reuse CSS variables** — copy `_WIDGET_CSS` verbatim and rename the root class prefix
5. **Copy the `send` / `setBusy` / `setStatus` / `applyTheme` helpers** — they are identical across widgets
6. **Wire new traitlets** — add only the fields the new UI needs

The perspective editor (`_perspective_editor.py`) is the canonical full implementation. Read it for a complete, production-tested example of trees, search, dirty tracking, confirmation dialogs, and save logic.

---

## When to Use This Skill

Use this skill when:
- You want to build a rich notebook UI that edits semantic model metadata
- You need a widget with a custom JavaScript front end and Python back end
- You want the UI to follow the exact visual and interaction pattern of the existing perspective editor
- You are adding another notebook editor widget in `semantic_model/`

---

## Reference Implementation

Treat [semantic_model/_perspective_editor.py](semantic-link-labs/src/sempy_labs/semantic_model/_perspective_editor.py) as the canonical example.

Important pieces:
- `_WIDGET_CSS` contains the full visual theme
- `_WIDGET_JS` contains the browser-side rendering and interaction logic
- `perspective_editor(...)` is the public Python entry point
- `connect_semantic_model(...)` supplies the metadata and persistence layer
- `anywidget.AnyWidget` and `traitlets` provide the sync bridge

---

## Required Structure

Build the widget in four layers:

1. Metadata collection in Python
2. Widget state definitions in Python
3. JavaScript rendering and event handlers
4. Python-side persistence handlers

Keep the function API narrow and notebook-friendly:

```python
def perspective_editor(
    dataset: str | UUID,
    workspace: Optional[str | UUID] = None,
    dark_mode: bool = False,
):
    ...
```

---

## Step 1: Load Model Metadata

Use `connect_semantic_model(..., readonly=True)` to gather the full state needed by the UI.

Capture:
- table names
- column names
- measure names
- hierarchy names
- hidden flags for tables and objects
- current perspectives
- perspective membership by table

Do this once up front so the widget can render from a complete metadata snapshot.

---

## Step 2: Define Widget State

Create an `anywidget.AnyWidget` subclass and sync only the state the browser needs:

- `metadata`
- `perspectives`
- `perspective_members`
- `selected_perspective`
- `status`
- `pending_action`
- `run`
- `dataset_name`
- `workspace_name`
- `dark_mode`

Keep the sync surface explicit. Anything not needed by the browser should stay in Python.

---

## Step 3: Build the Front End

Put the front-end code in a JavaScript string assigned to `_esm`.

The UI should include:
- a header with title and subtitle
- a perspective selector
- create, delete, and save actions
- a search field
- expand/collapse controls
- a tree of tables and child objects
- status and confirmation areas
- attribution text

Match the current editor pattern:
- rounded controls
- compact spacing
- light/dark theme support
- subtle status colors
- dirty-state indicators

Use semantic UI state rather than hard-coded assumptions:
- table-level selection state
- object-level dirty state
- pending new perspective tracking

---

## Step 4: Persist Changes from Python

Use a Python observer on the widget’s `run` trait to handle actions.

Supported actions should follow the existing pattern:
- `create`
- `delete`
- `save`

For saves:
- clear the existing perspective membership
- re-add full tables with `add_to_perspective` when every object is selected
- add individual columns, measures, and hierarchies one by one
- call `tom.model.SaveChanges()` only after the full update is assembled

For create/delete:
- update the model
- save changes
- refresh the widget state

---

## Step 5: Keep the Widget Alive

Store a Python reference to the widget after `display(widget)` so the observer is not garbage collected.

This is important for notebook widgets because the UI needs the Python callback to remain alive after the function returns.

---

## Step 6: Handle Dependencies

The widget requires `anywidget` and `traitlets`.

If those imports fail, raise a clear installation error telling the user to install `anywidget`.

Also make sure the package metadata includes `anywidget` as a dependency, as shown in [pyproject.toml](semantic-link-labs/pyproject.toml).

---

## Step 7: Register the Public API

Expose the function from [semantic_model/__init__.py](semantic-link-labs/src/sempy_labs/semantic_model/__init__.py) so it is available as `sempy_labs.semantic_model.perspective_editor`.

Update the codebase instructions if the public signature or behavior changes.

---

## Implementation Checklist

- Read the current model with `connect_semantic_model`
- Build a stable metadata dictionary for the widget
- Define synced widget fields with `traitlets`
- Render the UI from a single `_WIDGET_JS` payload
- Style the widget with a single `_WIDGET_CSS` payload
- Wire save/create/delete actions through a `run` counter or similar trigger
- Keep a strong Python reference to the widget
- Export the function in the package `__init__.py`

---

## Practical Guidance

If you want the widget to look and behave exactly like the current perspective editor, copy these design choices:
- compact panel width with a centered layout
- pill-shaped controls
- a searchable tree of tables and fields
- explicit dirty indicators
- dark mode toggle
- success/error/info status banners
- confirmation step before destructive actions

Prefer small, explicit state transitions over complex implicit ones. The current implementation is intentionally direct so notebook users can reason about what will be saved.
