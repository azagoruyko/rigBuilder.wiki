# RigBuilder 8.0.0

**RigBuilder** is a standalone application for managing scripts and complex hierarchies of scripts with connections and expressions. It connects to **Hosts** (Maya, Blender, Unreal Engine, Houdini, etc.) and executes modules inside, bringing the results back to the standalone UI.

---

## 🚀 Installation

Follow [this](https://github.com/azagoruyko/rigBuilder?tab=readme-ov-file#-quick-start) guide on the main page of the project.

---

## 📂 Project structure

| Component | Description |
| :--- | :--- |
| **core.py** | **Core Engine**: The fundamental API model for Modules and Attributes. This shared logic handles XML serialization, API registration, and value resolution, running across all layers: the Host application (DCC) and Client logic. |
| **`client/`** | **Client Layer**: Manages the bridge between the UI and remote host applications. Handles connection management, host execution orchestration, and command routing. |
| **`server/`** | **Server Layer**: Implements the ZMQ-based execution server and runner that lives inside the host application, enabling remote procedure calls and script execution. |
| **`server/hosts/`** | **Host Adaptations**: Specialized integrations for DCCs (Maya, Blender, Unreal, Houdini), registering host-specific operations and adapting the server to each application's environment. |
| **`ui/`** | **Visual Interface**: The primary user interface components and the main RigBuilder application window for project and workspace management. |
| **`qt.py`** | **Qt Compatibility**: Minimal shim providing a unified interface for both PySide2 and PySide6 across different host environments. |
| **`widgets/`** | **Runtime Utilities**: Widget utility functions and UI helper tools exposed to the module execution API for interactive runtime tasks. |
| **`modules/`** | **Unified Resource Library**: The centralized repository for all rig components and modules. Features automatic discovery and Git-backed versioning. |

**User-specific data** (created under `~/rigBuilder/`):

- `~/rigBuilder/settings.json` — user settings (`vscode`, `modulesPath`, `hostPort`, etc.)
- `~/rigBuilder/presets.json` — widgets presets
- `~/rigBuilder/hosts.json` — host port configurations
- `~/rigBuilder/workspace.xml` — workspace state (module tree, layout, expanded state)

---

## 🧑‍🎓 The basics

The main working element is a **module**. A module is a container with **attributes** and executable **Python** code.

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

**Unified Module Library**: RigBuilder uses a single, unified library for all modules. This simplifies versioning and sharing by allowing you to track changes through the built-in, Git-backed history browser.

**Resolve order** for referenced modules:

1. Configured Modules Path: Set via the module selector menu (stored in `~/rigBuilder/settings.json` as `modulesPath`).
2. Default installation path: `modules/` in the RigBuilder root.
3. Embedded data: Local structure from the current workspace file.

> **Note:** Modules are identified by `uid`, not by file name. You can rename or move files as long as the `uid` is preserved.

---

## 🔄 Module updates

**RigBuilder** automatically synchronizes modules and the UI tree with source files on disk. The application tracks changes to referenced modules and triggers a non-destructive reload to ensure your workspace always reflects the latest state of the library.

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

Use the **API Registry** to see all available functions and their signatures.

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

## 🖥️ Host adaptation

RigBuilder uses a **Standalone** application as the main UI, which communicates with a **Host** (Maya, Blender, Unreal, etc.) via **pyzmq**.

The **`server/hosts/`** package registers host-specific operations into **APIRegistry** inside the host process.

- `server/hosts/maya.py` — Maya specific logic.
- `server/hosts/blender.py` — Blender specific logic.
- `server/hosts/unreal.py` — Unreal specific logic.
- `server/hosts/standalone.py` — Default stubs.

---

## 🤖 Local AI Assistance

RigBuilder integrates with **Ollama** to provide local AI assistance for:

- **Auto-generating documentation**: Summarize module logic into clean Markdown.
- **Refactoring code**: Rewrite or optimize module scripts with AI guidance.
- **Commit message generation**: Automatically generate descriptive history logs based on changes.

To use these features, ensure Ollama is installed and running on your system. The default AI model can be configured via the `ollamaModel` key in your `~/rigBuilder/settings.json` file.

---

## ✏️ VSCode-based editing

Use the **Edit in VSCode** button to edit module code externally. RigBuilder handles the synchronization between VSCode and the standalone application.

---

## 📝 Markdown Documentation

All module documentation (the `doc` element) is now natively written and rendered using **Markdown**. This ensures your tool descriptions look modern and support rich formatting like tables, lists, and code blocks.

---

## 🧪 Testing

Run tests from the repository root:

```bash
pytest test_core.py -v
```
