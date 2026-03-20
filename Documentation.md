# RigBuilder

<div>
<img src="https://img.shields.io/github/v/release/azagoruyko/rigBuilder?logoColor=green&color=green"/>
</div>
<br>

**RigBuilder** is a Qt-based visual builder for Python tools. It targets DCC workflows (**Maya**, **Blender**, or any Python-capable host) and can also run **standalone**. You design modular tool graphs, save them as reusable XML, and author/run tools in the same interface.

---

## 📂 Project structure

| Path | Role |
| -- | -- |
| `core.py` | Module/attribute model, XML load/save, APIRegistry, module resolution |
| `workspace.py` | Workspace save/load (module tree, layout, expanded state) |
| `dcc/` | DCC abstraction: registers host-specific operations into APIRegistry |
| `dcc/maya.py` | Maya implementations (selection, undo, scene file, parent window) |
| `dcc/standalone.py` | Standalone stub implementations |
| `ui/` | UI components and main RigBuilder window |
| `ui/functionBrowser.py` | Scan Python files, inspect functions, run with generated controls |
| `ui/apiBrowser.py` | Browse APIRegistry contents (names, types, signatures) |
| `ui/moduleHistoryBrowser.py` | Module history: git-backed history, HTML browser, and UI |
| `ui/editor.py` | Embedded code editor |
| `ui/utils.py` | UI helper functions |
| `qt.py` | Compatibility shim for PySide2 / PySide6 |
| `utils.py` | Utility helpers |
| `run.py` | Standalone launcher |
| `widgets/core.py` | Widget utility functions exposed to runtime API |
| `widgets/ui.py` | Widget templates and base classes |
| `widgets/jsonWidget.py` | JSON editor widget |
| `modules/` | Default server modules folder (when no custom path is set) |
| `test_core.py` | Core unit tests |

**User-specific data** (created under `~/rigBuilder/`):

- `~/rigBuilder/modules/` — local modules (testing layer before publishing to server)
- `~/rigBuilder/settings.json` — user settings (`vscode`, `serverModulesPath`, etc.)
- `~/rigBuilder/workspace.xml` — workspace state (module tree, layout, expanded state)

---

## 📋 Requirements

- **Python** 3.7+
- **Qt bindings:** Maya usually provides PySide2; standalone can use PySide2 or PySide6

From `requirements.txt`:

- `PySide6>=6.0.0`
- `pytest>=7.0.0`
- `pytest-cov>=4.0.0`

---

## 🚀 How to run

### In Maya

DCC is auto-detected: if `maya.cmds` is already in `sys.modules`, RigBuilder uses the Maya backend.

```python
import rigBuilder.ui
rigBuilder.ui.mainWindow.show()
```

### Standalone 🖥️

When no DCC modules are loaded (e.g. running outside Maya), RigBuilder runs in standalone mode. 

```bash
python run.py
```

---

## 🧑‍🎓 The basics

The main working element is a **module** 📦. A module is a container with **attributes** and executable **Python** 🐍 code.

Modules are **hierarchical**. During execution, they run sequentially from top to bottom, starting from the currently selected module.

**Attribute data** is JSON-compatible:

- numbers: `12`, `3.14`, `-0.5`
- strings: `"hello"`
- lists: `[1, 2, 3]`
- dictionaries: `{"a": 1, "b": [1, 2]}`

**In module code**, three common access patterns per attribute:

| Pattern | Example | Use |
| -- | -- | -- |
| **Default value** | `@name` (e.g. `@input`) | Read/write the default value |
| **Full data** | `@name_data` (e.g. `@input_data`) | Full attribute data dict |
| **Setter** | `@set_name(value, key=None)` (e.g. `@set_input(3)`) | Set value (and optional key) |

Examples:

```python
@set_input(10)
@set_button("Run", "buttonLabel")
```

---

## 🔗 References

When saved, a module contains all of its children recursively. Each saved module has a unique **`uid`** used for reference resolving during load and update.

**Why server and local?** Local modules act as a **testing layer** for refining and validating modules before publishing them to the server. Having both paths lets you **build rigs and develop modules at the same time** without conflict. Local is checked first, so your overrides take effect while the rest of the pipeline still uses the server version.

**Resolve order** for referenced modules (default):

1. Local path: `~/rigBuilder/modules`
2. Server path: configurable (see below); defaults to `modules/` in the RigBuilder installation when unset
3. Embedded data from the current file

**Server modules path:** Set via the module selector menu: **Set server modules folder...** (or **Clear server modules folder** to use the default). Stored in `~/rigBuilder/settings.json` as `serverModulesPath`.

You can change resolve behavior in the module loading options in the UI.

> **Note:** Modules are identified by `uid`, not by file name. You can rename or move files as long as the `uid` is preserved.

---

## 🔄 Module updates

**Update** replaces a module’s structure with the one from its reference (by `uid`), so you get the latest version from local or server path. Your current **attribute values** for that module are kept when possible.

**What happens:**

1. Module must have a `uid` — otherwise update is skipped.
2. RigBuilder finds the reference (local → server → embedded).
3. Your current attribute values for this module are saved.
4. The module is replaced with the reference (new structure, new children).
5. Saved values are restored for attributes that still exist.

**Independent containers:** Treat each module as an independent container so you can copy and paste it without any trouble.

---

## 🔗 Connections

Attributes can be connected to parent, sibling, or nested module attributes.

- Only attributes of the **same widget type** can be connected.
- Connections are **bidirectional**.
- Connected attributes **push/pull** default values between each other.

---

## ⚡ Expressions

Each attribute can have a **Python expression** evaluated when the attribute value is pulled.

Edit the expression from the attribute context menu: **Edit expression**.

| Variable | Description |
| -- | -- |
| `value` | Current default value (modify to return a new value) |
| `data` | Full attribute data dictionary |

Expressions can read/write other attributes; **avoid cyclic dependencies**.

Connections and expressions can coexist: **connection resolves first**, then the expression runs.

---

## 🔌 APIRegistry (runtime API)

Runtime globals for module execution are managed by **`APIRegistry`**. Modules and the UI call DCC operations through APIRegistry instead of host-specific APIs (e.g. `maya.cmds`).

| Method | Description |
| -- | -- |
| `APIRegistry.register(name, obj)` | Register new object/function |
| `APIRegistry.registerStub(name)` | Register placeholder callable returning `None` |
| `APIRegistry.override(name, obj)` | Replace an existing registered object |
| `APIRegistry.unregister(name)` | Remove registered object |
| `APIRegistry.clear()` | Clear registry |
| `APIRegistry.api()` | Get runtime dictionary for `exec` |

**DCC stubs** (overridden by `dcc/maya.py` or `dcc/standalone.py`):

- `getSelectedNodes`, `selectNodes` — selection
- `getDccName` — host identification
- `getParentWindow` — Qt parent for dialogs
- `currentSceneFile` — current scene path
- `openUndoChunk`, `closeUndoChunk` — undo grouping

Example:

```python
APIRegistry.register("myCustomFunc", lambda x: x * 2)
APIRegistry.override("beginProgress", customProgressCallback)
```

Use the **API Browser** (from the main window) to inspect registered names and signatures.

---

## 📝 Writing module code

RigBuilder module code is **regular Python** with extra `@` attribute shorthand:

```python
@set_output(@input * 2)
```

**Runtime environment** — names available in module code:

| Name | Description |
| -- | -- |
| `module` | Current runtime module accessor (injected at execution) |
| `Module` | Runtime module loader/creator |
| `ch`, `chset`, `chdata` | Generic attribute access helpers |
| `copyJson` | Deep copy for JSON-compatible data |
| `error`, `warning` | Runtime logging/errors |
| `runButtonCommand` | Execute button widget command |
| `exit` | Stop current module execution |
| `beginProgress`, `stepProgress`, `endProgress` | Progress hooks (UI overrides stubs at runtime) |
| `clamp` | Clamp numeric values |
| `smartConversion` | Parse string as JSON with fallback |
| `fromSmartConversion` | Serialize value to string |
| `listLerp` | Linear interpolation for lists |
| `curve_evaluate`, `curve_evaluateFromX` | Curve widget evaluation helpers |
| `listBox_selected`, `listBox_setSelected` | ListBox helpers |
| `comboBox_items`, `comboBox_setItems` | ComboBox helpers |

Use the **API Browser** (from the main window) to see all available functions and their signatures.

Widget helper functions accept **widget data** as the first argument:

```python
selected = listBox_selected(chdata("/someList"))
p = curve_evaluateFromX(data, 0.5, epsilon=1e-5)
```

---

## 📦 Runtime modules

Create or load modules during execution with **`Module`**:

```python
mLeg = Module("biped/leg")  # relative path, absolute path, or uid
mLeg.attr.name.set("l_leg")
mLeg.attr.joint1.set("l_leg_1_joint")
mLeg.run()

mLeg.attr.name = "l_leg"  # shorthand
mLeg.attr.joints.set(["a", "b", "c"], "items")
jointItems = mLeg.attr.joints.get("items")
```

Access the **current** module via `module`:

```python
parentModule = module.parent()
parentModule.attr.input.set(5)
parentModule.child("someChild").attr.name.set("arm")
```

**Useful module methods:**

| Method | Description |
| -- | -- |
| `child`, `children` | Access children |
| `mute`, `unmute`, `muted` | Execution muting |
| `name` | Module name |
| `ch`, `chset`, `chdata` | Attribute accessors |
| `parent` | Parent module |
| `path` | Module path (`/root/.../current`) |
| `run` | Execute module |
| `glob` | Shared in-memory storage |

---

## 🔀 Generic attribute accessors

`ch`, `chset`, `chdata` support **relative or absolute path** addressing:

```python
v = ch("/input")
chset("../out", v)

items = ch("/lst")
chset("../child/combo", items, "items")
comboData = module.parent().chdata("/child/combo")
```

---

## ↔️ Push/pull behavior

Attribute resolution uses **push/pull**:

- **Writing** an attribute **pushes** the default value through connected attributes.
- **Reading** an attribute **pulls** the value from connected source attributes.

Only the **default value** is pushed/pulled. Expressions are evaluated during **pull** resolution.

---

## ♨️ In-memory shared data

Use **`module.glob`** for non-serialized runtime state:

```python
module.glob.someData = {"cache": [1, 2, 3]}

if not module.glob.requiredValue:
    warning("Cannot find requiredValue")
    exit()
```

`glob` is **shared** for all modules in the same runtime session.

---

## 💾 Workspace persistence

The **workspace** (module tree, layout, expanded state) is saved and restored automatically:

- **Save:** before each run, on quit
- **Load:** on startup (if the tree is empty)

Workspace restores modules without triggering an automatic update. File paths and per-module modification flags are preserved via meta data in `~/rigBuilder/workspace.xml`.

---

## 📋 Main UI menu

| Item | Description |
| -- | -- |
| **File → New** | Insert a new module |
| **File → Import** | Load module from XML |
| **File → Save** | Save module preserving `uid` |
| **File → Save as** | Save module with a new `uid` |
| **Edit → Update** | Resolve/update selected module from references |
| **Edit → Send to server** | Move local module to server path (requires server path to be set) |
| **Edit → Embed** | Remove `uid` and detach from reference updates |
| **Edit → Locate file** | Reveal source XML in file explorer |
| **Edit → Copy tool code** | Copy runnable tool snippet for selected module |
| **Edit → Documentation** | Open online docs |

**Module selector menu** (right-click in module tree or module browser):

- **Set server modules folder...** — Choose folder for shared/team modules
- **Clear server modules folder** — Revert to default (`modules/` in installation)
- **Open Folder** — Open module folder in file explorer
- **Reload** — Manually reload the module directory (auto-reload also watches for file changes)

---

## 🛠️ Tools (`RigBuilderTool`)

Run a module in a **compact tool window**:

```python
import rigBuilder.ui
rigBuilder.ui.RigBuilderTool("Tools/ExportBindPose.xml").show()
```

`spec` can be a **relative path**, **absolute path**, or **`uid`**.

| Argument | Description |
| -- | -- |
| `child` (int or str) | Run a specific child by index or name |
| `size` (number or [w, h]) | Explicit window size (auto-size if omitted) |

---

## 🔍 Function Browser

The **Function Browser** scans a folder of Python files, discovers top-level functions, builds temporary RigBuilder controls from function signatures, and runs selected functions with user-provided arguments.

- Folder scan + live filter (with clear-filter button)
- Signature and docstring preview
- Generated attribute UI from `inspect.signature` (uses `lineEditAndButton` for str/int/float)
- Captured stdout/stderr log pane
- Context actions to add function wrappers into RigBuilder

Open it from the main window: **Function Browser** button.

---

## 🖥️ DCC adaptation

DCC is **auto-detected** from already-loaded modules (no environment variable):

- `maya` — when `maya.cmds` is in `sys.modules` (e.g. running inside Maya)
- `standalone` — otherwise; used when running `run.py` or outside any host

The **`dcc/`** package registers host-specific operations into **APIRegistry**:

- `dcc/maya.py` — selection, undo chunks, current scene file, parent window
- `dcc/standalone.py` — stub implementations returning `None` or empty values

To support another host (e.g. Blender), add a `dcc/blender.py` that overrides the DCC stubs and extend `detectDcc()` in `dcc/__init__.py` to return the host name and register the new module.

---

## ✏️ VSCode-based editing

Use the **Edit in VSCode** button in the code panel to edit module code externally.

- **Editor executable** is configured in `~/rigBuilder/settings.json` via the `vscode` key (default: `code`).
- RigBuilder creates `~/rigBuilder/vscode/` helper files automatically.
- `@` variables are translated to `attr_` names in generated Python files so the code is valid Python.
- Saving the file in your editor pushes changes back into RigBuilder.

**Do not modify** the generated first line in module files.

---

## 🧩 Custom widgets

To implement a **custom attribute widget**:

1. Inherit from `TemplateWidget` in `widgets/ui.py`.
2. Implement:
   - `getJsonData()`
   - `setJsonData(data)`
3. Register the class in `TemplateWidgets`.
4. Emit `somethingChanged` whenever state changes.

Minimal example:

```python
class CheckBoxTemplateWidget(TemplateWidget):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        layout = QVBoxLayout()
        self.setLayout(layout)
        layout.setContentsMargins(QMargins())

        self.checkBox = QCheckBox()
        self.checkBox.stateChanged.connect(lambda _=None: self.somethingChanged())
        layout.addWidget(self.checkBox)

    def getJsonData(self):
        return {"checked": self.checkBox.isChecked(), "default": "checked"}

    def setJsonData(self, data):
        with blockedWidgetContext(self.checkBox) as widget:
            widget.setChecked(data["checked"])
```

---

## 🧪 Testing

Run tests from the repository root:

```bash
pytest test_core.py -v
pytest test_core.py --cov=core --cov-report=term-missing
```

---

## 📄 Example module

Use **`modules/example.xml`** as a practical reference for:

- Attribute templates (`lineEditAndButton`)
- Expressions and connections
- Runtime API usage patterns
