# RigBuilder 7.0.0

**RigBuilder** is a standalone application for managing scripts and complex hierarchies of scripts with connections and expressions. It connects to **Hosts** (Maya, Blender, Unreal Engine, Houdini, etc.) and executes modules inside, bringing the results back to the standalone UI.

---

## 📂 Project structure

| Path | Role |
| -- | -- |
| `core.py` | Module/attribute model, XML load/save, APIRegistry, module resolution |
| `workspace.py` | Workspace save/load (module tree, layout, expanded state) |
| `client/` | Standalone client logic: connection manager, host executor, and UI bridge |
| `server/` | Host-side code: ZMQ server and execution runner |
| `server/hosts/` | Host adaptation: registers host-specific operations (Maya, Blender, Unreal, Houdini) |
| `ui/` | UI components and main RigBuilder window |
| `ui/editor.py` | Embedded code editor |
| `qt.py` | Compatibility shim for PySide2 / PySide6 |
| `run.py` | Standalone launcher |
| `widgets/core.py` | Widget utility functions exposed to runtime API |
| `widgets/ui.py` | Widget templates and base classes |
| `modules/` | Default public modules folder (when no custom path is set) |

**User-specific data** (created under `~/rigBuilder/`):

- `~/rigBuilder/private/` — private modules (testing layer before publishing to public)
- `~/rigBuilder/settings.json` — user settings (`vscode`, `publicModulesPath`, `hostPort`, etc.)
- `~/rigBuilder/hosts.json` — host port configurations
- `~/rigBuilder/workspace.xml` — workspace state (module tree, layout, expanded state)

---

## 📋 Requirements

- **Python** 3.9+
- **Qt bindings:** PySide6 (used for the standalone UI)
- **pyzmq:** For connectivity between Standalone and Hosts

From `requirements.txt`:

- `PySide6>=6.0.0`
- `pyzmq>=24.0.0`
- `markdown>=3.0.0`
- `pytest>=7.0.0`

---

## 🚀 How to run

### 1. Launch Standalone 🖥️

RigBuilder runs as a primary standalone application.

```bash
python run.py
```

### 2. Host Setup (Connectivity) 🔗

To execute modules inside a **Host**, you must install **`pyzmq`** in your host's Python environment and start the RigBuilder server within the host.

- **Maya**: `mayapy -m pip install pyzmq`
- **Blender**: Install `pyzmq` via Blender's internal Python.
- **Unreal Engine**: Enable "Python Editor Script Plugin" and install `pyzmq`.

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

**Why public and private?** Private modules act as a **testing layer** for refining and validating modules before publishing them to the public path. Having both paths lets you **build rigs and develop modules at the same time** without conflict. Private is checked first, so your overrides take effect while the rest of the pipeline still uses the public version.

**Resolve order** for referenced modules (default):

1. Private path: `~/rigBuilder/private`
2. Public path: configurable (see below); defaults to `modules/` in the RigBuilder installation when unset
3. Embedded data from the current file

**Public modules path:** Set via the module selector menu: **Set public modules folder...** (or **Clear public modules folder** to use the default). Stored in `~/rigBuilder/settings.json` as `publicModulesPath`.

You can change resolve behavior in the module loading options in the UI.

> **Note:** Modules are identified by `uid`, not by file name. You can rename or move files as long as the `uid` is preserved.

---

## 🔄 Module updates

**Update** replaces a module’s structure with the one from its reference (by `uid`), so you get the latest version from private or public path. Your current **attribute values** for that module are kept when possible.

---

## 🔗 Connections

Attributes can be connected to parent, sibling, or nested module attributes.

- Only attributes of the **same widget type** can be connected.
- Connections are **bidirectional**.
- Connected attributes **push/pull** default values between each other.

---

## ⚡ Expressions

Expressions are evaluated at the time of value resolution on both the **client side** (standalone app) for UI responsiveness and the **host side** during module execution.

---


## 📝 Writing module code

RigBuilder module code is **regular Python** with extra `@` attribute shorthand:

```python
@set_output(@input * 2)
```

**Runtime environment** — symbols available in module code. Note that **module execution and button commands** are always processed on the **Host** side:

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

---

## 📦 Runtime modules

Create or load modules during execution with **`Module`**:

```python
mLeg = Module("biped/leg")  # relative path, absolute path, or uid
mLeg.attr.name.set("l_leg")
mLeg.attr.joint1.set("l_leg_1_joint")
mLeg.run()
```

---

## 🔀 Generic attribute accessors

`ch`, `chset`, `chdata` support **relative or absolute path** addressing:

```python
v = ch("/input")
chset("../out", v)
```

---

## ↔️ Push/pull behavior

Attribute resolution uses **push/pull**:

- **Writing** an attribute **pushes** the default value through connected attributes.
- **Reading** an attribute **pulled** the value from connected source attributes.

Expressions are evaluated during **pull** resolution on the client side.

---

## ♨️ In-memory shared data

Use **`module.glob`** for non-serialized runtime state. `glob` is **shared** for all modules in the same runtime session (it exists on the **Host** side during module execution).

---

## 💾 Workspace persistence

The **workspace** (module tree, layout, expanded state) is saved and restored automatically by the standalone client.

---

## 📋 Main UI menu

| Item | Description |
| -- | -- |
| **File → New** | Insert a new module |
| **File → Import** | Load module from XML |
| **File → Save** | Save module preserving `uid` |
| **File → Save as** | Save module with a new `uid` |
| **Edit → Update** | Resolve/update selected module from references |
| **Edit → Send to public** | Move private module to public path |
| **Edit → Locate file** | Reveal source XML in file explorer |


---

## 🔍 Function Browser

Scans a folder of Python files, discovers functions, and runs them via the bridge.

---

## 🖥️ Host adaptation

RigBuilder uses a **Standalone** application as the main UI, which communicates with a **Host** (Maya, Blender, Unreal, etc.) via **pyzmq**.

The **`server/hosts/`** package registers host-specific operations into **APIRegistry** inside the host process.

- `server/hosts/maya.py` — Maya specific logic.
- `server/hosts/blender.py` — Blender specific logic.
- `server/hosts/unreal.py` — Unreal specific logic.
- `server/hosts/standalone.py` — Default stubs.

---

## ✏️ VSCode-based editing

Use the **Edit in VSCode** button to edit module code externally. RigBuilder handles the synchronization between VSCode and the standalone application.

---

## 🧪 Testing

Run tests from the repository root:

```bash
pytest test_core.py -v
```
