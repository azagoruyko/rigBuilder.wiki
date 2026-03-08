# RigBuilder

<div>
<img src="https://img.shields.io/github/v/release/azagoruyko/rigBuilder?logoColor=green&color=green"/>
</div>
<br>

RigBuilder is a Qt-based visual builder for Python tools. It is designed for DCC workflows (Maya by default), but it can also run in standalone mode.

It lets you:
* design modular tool graphs and save them as reusable XML assets.
* author and execute tools in the same interface.
* quickly discover Python functions through a live Function Browser that auto-generates argument controls.

## Project structure

Main files and folders:
- `core.py` - module/attribute model, XML load/save, runtime API registry.
- `ui.py` - main RigBuilder window and authoring workflow.
- `functionBrowser.py` - scan Python files, inspect functions, run with generated controls.
- `editor.py` - embedded code editor.
- `workspace.py` - save/load workspace state.
- `qt.py` - compatibility shim for `PySide2` / `PySide6`.
- `utils.py` - utility helpers.
- `ui_utils.py` - UI helper functions.
- `run.py` - standalone launcher.
- `widgets/`
  - `core.py` - widget utility functions exposed to runtime API.
  - `ui.py` - widget templates and base classes.
  - `jsonWidget.py` - JSON editor widget.
- `modules/` - built-in modules (server path inside repository).
- `test_core.py` - core unit tests.

User-specific data is created in `~\rigBuilder\`:
- `~\rigBuilder\modules\` - local modules.
- `~\rigBuilder\settings.json` - user settings (for example, editor executable).
- `~\rigBuilder\workspace.xml` - workspace state.

## Requirements

- Python `3.7+`
- Qt bindings:
  - Maya usually provides `PySide2`
  - standalone can run with `PySide2` or `PySide6`

From `requirements.txt`:
- `PySide6>=6.0.0`
- `pytest>=7.0.0`
- `pytest-cov>=4.0.0`

## How to run

### Maya mode (default)

If `RIG_BUILDER_DCC` is not set, RigBuilder assumes `maya`.

```python
import rigBuilder.ui
rigBuilder.ui.mainWindow.show()
```

### Standalone mode

`run.py` sets `RIG_BUILDER_DCC=standalone` before loading the UI.

```bash
python run.py
```

## The basics

The main working element is a **module**.  
A module is a container with attributes and executable Python code.

Modules are hierarchical. During execution, modules run sequentially from top to bottom, starting from the currently selected module.

Attribute data is JSON-compatible:
- numbers: `12`, `3.14`, `-0.5`
- strings: `"hello"`
- lists: `[1, 2, 3]`
- dictionaries: `{"a": 1, "b": [1, 2]}`

For each attribute, there are three common access patterns in module code:
- **Default value** via `@name` (for example `@input`)
- **Full data** via `@name_data` (for example `@input_data`)
- **Setter function** via `@set_name(value, key=None)` (for example `@set_input(3)`)

Examples:
```python
@set_input(10)
@set_button("Run", "buttonLabel")
```

## References

When saved, a module contains all of its children recursively.  
Each saved module has a unique ID (`uid`) used for reference resolving during loading and updating.

Default resolve order for referenced modules:
1. local path (`~\rigBuilder\modules`)
2. repository modules path (`modules/`)
3. embedded data from the current file

You can change resolve behavior in the module loading options in the UI.

> Modules are identified by `uid`, not by file name. You can rename/move files as long as the `uid` is preserved.

## Module updates

During update:
1. if module has no `uid`, update is skipped
2. find reference by the resolving rules above
3. save current module attribute values
4. replace module structure with the reference module
5. restore saved values for the current module attributes

Important behavior: during update, RigBuilder restores saved values only for attributes that belong directly to the updated module. Values inside child modules are not preserved unless those child modules restore their own values separately.

## Connections

Attributes can be connected to parent, sibling, or nested module attributes.

- only attributes of the same widget type can be connected
- connections are bidirectional
- connected attributes push/pull default values between each other

## Expressions

Each attribute can have a Python expression that is evaluated when the attribute value is pulled.

Edit expression from the attribute context menu (`Edit expression`).

Expression variables:

| Variable | Description |
| -- | -- |
| `value` | current default value (modify this variable to return a new value) |
| `data` | full attribute data dictionary |

Expressions can read/write other attributes, but cyclic dependencies must be avoided.

Connections and expressions can coexist: connection resolves first, expression runs after.

## APIRegistry (runtime API)

Runtime globals for module execution are managed by `APIRegistry`.

Core methods:

| Method | Description |
| -- | -- |
| `APIRegistry.register(name, obj)` | register new object/function |
| `APIRegistry.registerStub(name)` | register placeholder callable returning `None` |
| `APIRegistry.override(name, obj)` | replace an existing registered object |
| `APIRegistry.unregister(name)` | remove registered object |
| `APIRegistry.clear()` | clear registry |
| `APIRegistry.api()` | get runtime dictionary for `exec` |

Example:
```python
APIRegistry.register("myCustomFunc", lambda x: x * 2)
APIRegistry.override("beginProgress", customProgressCallback)
```

## Writing module code

RigBuilder module code is regular Python with extra `@` attribute shorthand:

```python
@set_output(@input * 2)
```

The runtime environment includes:

| Name | Description |
| -- | -- |
| `module` | current runtime module accessor (injected at execution) |
| `Module` | runtime module loader/creator |
| `ch`, `chset`, `chdata` | generic attribute access helpers |
| `copyJson` | deep copy for JSON-compatible data |
| `error`, `warning` | runtime logging/errors |
| `runButtonCommand` | execute button widget command |
| `exit` | stop current module execution |
| `beginProgress`, `stepProgress`, `endProgress` | progress hooks (UI overrides stubs at runtime) |
| `clamp` | clamp numeric values |
| `smartConversion` | parse string as JSON with fallback |
| `fromSmartConversion` | serialize value to string |
| `listLerp` | linear interpolation for lists |
| `curve_evaluate`, `curve_evaluateFromX` | curve widget evaluation helpers |
| `listBox_selected`, `listBox_setSelected` | listBox helpers |
| `comboBox_items`, `comboBox_setItems` | comboBox helpers |

Widget helper functions accept **widget data** as the first argument.

```python
selected = listBox_selected(chdata("/someList"))
p = curve_evaluateFromX(data, 0.5, epsilon=1e-5)
```

## Runtime modules

You can create or load modules during execution with `Module`:

```python
mLeg = Module("biped/leg")  # relative path, absolute path, or uid
mLeg.attr.name.set("l_leg")
mLeg.attr.joint1.set("l_leg_1_joint")
mLeg.run()

mLeg.attr.name = "l_leg"  # shorthand
mLeg.attr.joints.set(["a", "b", "c"], "items")
jointItems = mLeg.attr.joints.get("items")
```

Access current module via `module`:

```python
parentModule = module.parent()
parentModule.attr.input.set(5)
parentModule.child("someChild").attr.name.set("arm")
```

Useful module methods:

| Function | Description |
| -- | -- |
| `child`, `children` | access children |
| `mute`, `unmute`, `muted` | execution muting |
| `name` | module name |
| `ch`, `chset`, `chdata` | attribute accessors |
| `parent` | parent module |
| `path` | module path (`/root/.../current`) |
| `run` | execute module |
| `glob` | shared in-memory storage |

## Generic attribute accessors

`ch`, `chset`, `chdata` support relative/absolute path addressing.

```python
v = ch("/input")
chset("../out", v)

items = ch("/lst")
chset("../child/combo", items, "items")
comboData = module.parent().chdata("/child/combo")
```

## Push/pull behavior

Attribute resolution internally uses push/pull:
- writing an attribute pushes default value through connected attributes
- reading an attribute pulls value from connected source attributes

Only the default value is pushed/pulled through connections.  
Expressions are evaluated during pull resolution.

## In-memory shared data

Use `module.glob` for non-serialized runtime state:

```python
module.glob.someData = {"cache": [1, 2, 3]}

if not module.glob.requiredValue:
    warning("Cannot find requiredValue")
    exit()
```

`glob` is shared for all modules within the same runtime session.

## Main UI menu

Common actions:

| Item | Description |
| -- | -- |
| `File -> New` | insert a new module |
| `File -> Import` | load module from XML |
| `File -> Save` | save module preserving `uid` |
| `File -> Save as` | save module with a new `uid` |
| `Edit -> Update` | resolve/update selected module from references |
| `Edit -> Send to server` | move local module to repository `modules/` path |
| `Edit -> Embed` | remove `uid` and detach from reference updates |
| `Edit -> Locate file` | reveal source XML in file explorer |
| `Edit -> Copy tool code` | copy runnable tool snippet for selected module |
| `Edit -> Documentation` | open online docs |

## Tools (`RigBuilderTool`)

You can run a module in a compact tool window:

```python
import rigBuilder.ui
rigBuilder.ui.RigBuilderTool("Tools/ExportBindPose.xml").show()
```

`spec` can be a relative path, absolute path, or `uid`.

Keyword arguments:

| Argument | Description |
| -- | -- |
| `child` (`int` or `str`) | run a specific child by index or name |
| `size` (`number` or `[w, h]`) | explicit window size (auto-size if omitted) |

## Function Browser

`Function Browser` scans a folder with Python files, discovers top-level functions, builds temporary RigBuilder controls from function signatures, and executes selected functions with user-provided arguments.

Highlights:
- folder scan + live filter
- signature/docstring preview
- generated attribute UI from `inspect.signature`
- captured stdout/stderr log pane
- context actions to add function wrappers into RigBuilder

Open it from the main window: `Function Browser` button.

## DCC adaptation

RigBuilder reads `RIG_BUILDER_DCC`:
- `maya` (default when variable is missing)
- `standalone` (used by `run.py`)

DCC-specific behavior is implemented in `ui.py`.

## VSCode-based editing

Use the `Edit in VSCode` button in the code panel to edit module code externally.

- Editor executable is configured in `~\rigBuilder\settings.json` via `vscode` key (default: `code`).
- RigBuilder creates `~\rigBuilder\vscode\` helper files automatically.
- `@` variables are translated to `attr_` names in generated Python files so code is valid Python syntax.
- Saving the file in your editor pushes changes back into RigBuilder.

Do not modify the generated first line in module files.

## Custom widgets

To implement a custom attribute widget:
1. inherit from `TemplateWidget` in `widgets/ui.py`
2. implement:
   - `getJsonData()`
   - `setJsonData(data)`
3. register class in `TemplateWidgets`
4. emit `somethingChanged` whenever state changes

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

## Testing

Run tests from repository root:

```bash
pytest test_core.py -v
pytest test_core.py --cov=core --cov-report=term-missing
```

## Example module

Use `modules/example.xml` as a practical reference for:
- attribute templates,
- expressions and connections,
- runtime API usage patterns.
