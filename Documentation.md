# Rig Builder

<div>
<img src="https://img.shields.io/github/v/release/azagoruyko/rigBuilder?logoColor=green&color=green"/>
</div>
<br>

Rig Builder is a flexible and extendable UI maker for your Python scripts. The tool can be used in any DCC which supports Qt/Pyside.

## Project structure
The project consists of the following main components:
* `core.py` - Core module and attribute classes, APIRegistry for runtime API
* `ui.py` - Main user interface implementation
* `widgets/` - Widget package:
  * `core.py` - Widget data manipulation functions (curve evaluation, listBox operations, etc.)
  * `ui.py` - Widget UI templates and definitions
  * `jsonWidget.py` - JSON widget implementation
* `editor.py` - Code editor functionality
* `utils.py` - Utility functions
* `ui_utils.py` - UI utility functions
* `run.py` - Standalone application entry point
* `modules/` - Module storage (server path):
  * `example.xml` - Example module demonstrating features
  * `Tools/` - Tool modules

User-specific modules are stored in `%USERPROFILE%\rigBuilder\modules\` (local path).

## Requirements
- **Python**: 3.7 or higher
- **PySide6**: 6.0.0 or higher (not required for Maya, as it's included)

## How to run
**Standalone mode:**
```bash
python run.py
```

**DCC Integration (Maya, etc.):**
Add *rigBuilder* folder to your script path and run the following:
```python
import rigBuilder.ui
rigBuilder.ui.mainWindow.show()
```
## The Basics
The main working element is a module. The module is a container with attributes and executable Python code.
Modules can be hierarchically linked. Data is stored in attributes. Attribute is a field that contains json-compatible data:
* Numbers  -  `12, 3.14, -0.123`
* Strings  -  `Hello world!`
* Lists  -  `[This, list, [1,2,3]]`
* Dictionaries  -  `{a: 1, b: 2, list:[1,2,3]}`

The attributes store all the information about the corresponding widget. 

Modules are launched sequentially from top to bottom in the hierarchy, starting from the current module. In the module code, its own attributes are available as variables with `@` prefix.

There are three kinds of variables for each attribute:
* **Default value** (`@`).<br>
  Attribute name prefixed with `@`: `@input`, `@curve`.<br> 
  This is the value the widget represents.

* **Full data** (`@_data`).<br>
  `@input_data`, `@curve_data`.<br>
  By changing this data, you can edit the behavior of the widget. 

* **Setter function** (`@set`) <br>
  `@set_input(3)`, `@set_list([1,2,3,4])`<br>
  By default it sets the default value of the attribute.<br>
  You can specify the second argument which is a data key to set.<br>
  `@set_input("Click me", "buttonLabel")`<br>

## References
When saved, the module contains all its children recursively, so it's safe to transfer the topmost module only. Each saved module has its own unique id (uuid), which is used in reference resolving when the module is loading. 
By default, when a module with uuid is loading, it tries to update its own data by finding the reference module in the following sequence:
* Search module with the same uuid in local path.
* If not found, search in server path.
* If not found, load from the current file.
                                              
You can change the loading behavior in the Module Selector (when TAB pressed). 

This approach allows you to work on modules (locally) and at the same time not have problems with existing modules on server.

![warning](https://github.com/user-attachments/assets/17af7f29-f15d-42c3-8a5a-ef516d81249c)
**The modules are identified by their uuid, so you can place the files as you want and even rename them. Just make sure you don't change uuid, otherwise you may lose references.**

## Module updates
The next scheme is used once a module is resolving during an updating phase.
* If the module has no uid, update nothing!
* Otherwise, find the reference file by following the Reference scheme (see above).
* Then current attributes' values are saved, then the reference module is replacing the current one, then values are restored.

Imagine the hierarchy like this:
```
rig
  parent   uid
  |  .input1 = 1
  |  .input2 = 2
  |  
  |  child
  |    .input1 = 3

  others   uid  
```
During the updating phase of `parent` module it's actually resolved like this:
* Keep `input1` and `input2` values.
* Completely recreate `parent` module with the reference module.
* Restore values kept in the first step.

So this means that the hierarchy of `parent` can be completely changed (matching the reference module). 

![warning](https://github.com/user-attachments/assets/17af7f29-f15d-42c3-8a5a-ef516d81249c)
**Here only `parent`'s attributes are restored. Not `child` (which loaded from the reference module)!**


## Connections
Attributes can be connected to each other. You can either connect to the parent attributes or the neighbor modules' attributes in any nesting. 
Thus, any parent module can always be considered completely independent (since no child can communicate with attributes above the parent). 
Only attributes with the same widget type can be connected. Connections are bidirectional, so you can change either end of the connection.

<img src="https://github.com/user-attachments/assets/e821cc06-08f8-4c72-a509-3e11cc06c584" width="400"/>

## Expressions
Each attribute can have a python expression attached to it, which is evaluated once the value of the attribute is requested.
It can be user interactions, `ch/chdata`, `module.attr.someAttr.get/data` functions.

To setup the expression click `Edit expression` in the attribute's context menu (right clicking its name).
An expression can access all API available for the code, but on top it has the following important variables.

| Variable | Description |
| -- | -- |
| `value` | Current value of the attribute, you should modify it in the script! |
| `data` | The attribute's full data, you can modify it directly |

Expressions can fully read and write other attributes, but make sure you avoid cycles.

Moreover, **an attribute can have both an expression and a connection!** In this way, the connection is resolved first, then goes the expression evaluation!

Expressions can greatly increase your tools' interactivity!

## Module representation
![module representation](https://user-images.githubusercontent.com/9614751/187194450-2c509e82-cb81-444d-b449-ed976985c654.png)

## APIRegistry - Runtime API Management
All functions and objects available to modules at runtime are managed through the `APIRegistry` static class. This provides a clean interface for registering, overriding, and accessing runtime functionality.

**Core methods:**
| Method | Description |
| -- | -- |
| `APIRegistry.register(name, func)` | Register new function or object in API |
| `APIRegistry.registerStub(name)` | Register placeholder that returns None (for optional functions) |
| `APIRegistry.override(name, func)` | Replace existing function (e.g., stub with real implementation) |
| `APIRegistry.unregister(name)` | Remove registered object from API |
| `APIRegistry.clear()` | Clear all registered objects |
| `APIRegistry.api()` | Get dictionary of all registered objects for exec() |

Example:
```python
# Register custom function
APIRegistry.register("myCustomFunc", lambda x: x * 2)

# Override UI stub with real implementation when UI is loaded (see ui.py)
APIRegistry.override("beginProgress", myProgressFunc)

# Access in module code
result = myCustomFunc(5)  # returns 10
```

All default functions listed below are registered through APIRegistry at startup.

## Writing code
In general, the code is written in a usual way, except that you can use attribute variables with `@` notation like `@set_output(@input * 2)`
In addition, there are toplevel objects and functions available for modules (from APIRegistry).

| Variable | Description |
| -- | -- |
| `module` | Current module accessor |
| `Module` | Runtime module creator |
|`ch/chset/chdata` | Generic attribute accessors |
|`copyJson` | Fast copy json-compatible data |
|`error/warning`  | Error and warning in the log |
|`runButtonCommand`  | Execute a button's command |
| `exit` | Exit the currently executing module |
| `beginProgress/stepProgress/endProgress` | Can be used for long tasks to indicate their progress |
|`clamp` | Clamp value between low and high bounds |
|`smartConversion` | Parse string as JSON, fallback to string |
|`fromSmartConversion` | Convert value to string using JSON for non-strings |
|`listLerp` | Linear interpolation between two lists |
|`curve_evaluate` | Evaluate bezier curve at parameter (0-1) |
|`curve_evaluateFromX` | Evaluate bezier curve at specific X coordinate |
|`listBox_selected`  |	For listBox widget. Return selected items |
|`listBox_setSelected`  |	For listBox widget. Set selected items by indices |
|`comboBox_items` | For comboBox widget. Get items list |
|`comboBox_setItems` | For comboBox widget. Set items list |
| Others | Use `APIRegistry.register()` to add custom functions or `widgets/core.py` for widget-specific functions |

![warning](https://github.com/user-attachments/assets/17af7f29-f15d-42c3-8a5a-ef516d81249c)
**All widget specific functions accept data as their first argument!**

```python
selected = listBox_selected(chdata("/someList")) # widgets API requires data for the first argument
p = curve_evaluateFromX(data, 0.5, epsilon=1e-5) # if you write an expression for curve widget
```
Also check `modules/example.xml` module for the latest functionality and examples of how to use various features.

## Runtime modules
Modules can be created in scripts during their evaluation with `Module` class.
```python
mleg = Module("biped/leg") # can be absolute/relative path or uid
mleg.attr.name.set("l_leg")
mleg.attr.joint1.set("l_leg_1_joint")
mleg.run()

# setting attributes can be even simpler
mleg.attr.name = "l_leg"

# also it's possible to set specific data keys
mleg.attr.joints.set(["a", "b", "c"], "items") # update 'items' data key

# get specific keys
joints = mleg.attr.joints.get("items") # get 'items'
```
You can also access the currently executing module with `module` variable.
```python
p = module.parent()
p.attr.input.set(5)
p.child("someChild").attr.name.set("arm")
```
So `@` notation is actually a shortcut for `module.attr.your_attr` set and get functions.

The following functions available for modules.
| Function| Description |
| -- | -- |
|`child` | Get a child either by its index or name |
|`children` | Get children as list|
|`mute/unmute/muted` | Muted modules are not executed indirectly (only by Run button or with `Module.run`) |
| `name` | Get the module's name |
| `ch/chset/chdata`| Attribute accessors for the module, see below |
| `parent` | Get a parent module |
| `path` |  Get a path, like `/root/child/other/.../currentModule`|
| `run` | Execute the module, return its locals |
| `glob` | See below |

For all the functions see `Module` and `Attribute` implementations inside `core.py`.

## Generic attribute accessors
You can use generic `ch` and `chset` functions for working with attributes. They support setting data keys as well as default values.
```python
v = ch("/input") # get the current module's input attribute
chset("../out", v) # set the value to the parent's out attribute

v = ch("/lst") # get list's items, default value
chset("../child/combo", v, "items") # set comboBox's items key

combo = module.parent().ch("/child/combo") # ch/chset/chdata can be called from the module as well
```

It's possible to read all attribute's data with `chdata` function or its equivalent `module.attr.someAttr.data` function.
```python
data = module.attr.someAttr.data()
data["items"] = [1,2,3] # change data somehow
module.attr.someAttr.setData(data)
```

Most of time you don't want to change the whole data directly, only the default value or the keys with `chset` function.

## Behind the bar of Attribute functions
All the above functions like `ch`, `chset` work internally with the mechanism called _push and pull_.

Each time you set the attribute (any possible way), it pushes the data up to the next connected attribute (recursively). 
So that's how the connection is implemented. 

Each time your read the attribute it pulls the data from the connected attribute (recursively).

![warning](https://github.com/user-attachments/assets/17af7f29-f15d-42c3-8a5a-ef516d81249c)
**Only the default value is pushed and pulled!**

This means that the behavior of each attribute (widget) is independent, but the default value can be connected.

**Expressions are always evaluated during the pull process when the connection is resolved!**

## In-memory data
Sometime you want to keep some data between run sessions or transfer non-json data between modules.
For this purpose you can use `Module.glob` dictionary variable like this.

```python
module.glob.someData = SomeComplexObject()

if not module.glob.otherVar: # set None if not found
   warning("Cannot find otherVar")
   exit() # terminate the current module
```

Every module has the same `glob` so it works as a global variable for all modules.

## Menu
Here is a description of menu elements from the main window.
| Item | Description |
| -- |--|
| `File->Save` | Save the module keeping its uuid |
| `File->Save as`| Generate new uuid and save|
| `Edit->Update`| Update the current module based on the reference schemes (see Reference above) |
| `Edit->Send to server` | Move the module out of the local folder and place it inside the server folder keeping the relative path |
| `Edit->Embed` | Remove the module's uuid, making it independent of any references. Update won't work anymore|

## Custom widget
Currently a lot of widgets available for your attributes.

<img src="https://github.com/user-attachments/assets/335579ed-4bac-4673-b218-0b42da5ec12d" width=400>

If you want to create new attribute widget, you need to define a class derived from `TemplateWidget` (defined in `widgets/ui.py`).
For this class, you need to implement two functions:
* `getJsonData()`<br>
  The function should return the state of the widget in json format, where the key "default" must point to another key, which will be the default value for the attribute.<br>
  For example: `{"text": "hello world", "default": "text"}`
  
* `setJsonData(data)`<br>
  The function should set the widget to match data.
  By executing `setJsonData(getJsonData())` the widget must guarantee that the state is not changed.

![warning](https://github.com/user-attachments/assets/17af7f29-f15d-42c3-8a5a-ef516d81249c)
Any changes in the state of the widget must emit `somethingChanged` signal of the base class. For example, `stateChanged`, `textChanged`, and other signals must call `self.somethingChanged.emit()`. Thus, working with the interface the tool receives all registered changes of the widget and saves the json state to the corresponding attribute of the module.

In `widgets/ui.py` you need to register the name of the created widget in the `TemplateWidgets` variable.

Below is an example of custom checkBox widget. Notice the class name and the implementation of the two main methods `getJsonData` and `setJsonData`.
```python
class CheckBoxTemplateWidget(TemplateWidget):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        layout = QVBoxLayout()
        self.setLayout(layout)
        layout.setContentsMargins(QMargins())

        self.checkBox = QCheckBox()
        self.checkBox.stateChanged.connect(lambda _=None: self.somethingChanged()) # stateChanged accepts a single argument, ignore it
        layout.addWidget(self.checkBox)
    
    def getDefaultData(self): # this can also be overridden to display the generic value for this widget
        return {"checked": False, "default": "checked"}

    def getJsonData(self):
        return {"checked": self.checkBox.isChecked(), "default": "checked"}

    def setJsonData(self, value):
        with blockedWidgetContext(self.checkBox) as w: # to avoid cycles
            w.setChecked(value["checked"])
```

## Tools
Each module can be run in a separate window as a tool.

<img src="https://github.com/user-attachments/assets/2f943b33-0d7b-4df5-af05-306b2b256387" width="300"/>

Use _Copy tool code_ menu to copy to clipboard the tool code for your module.

```python
import rigBuilder.ui
rigBuilder.ui.RigBuilderTool("Tools/ExportBindPose.xml").show() # path can be relative, absolute or specified by uid
```

`RigBuilderTool` supports the following keyword arguments.
| Argument | Description |
| -- |--|
| `child` (int or str) | Selects the corresponding child by its name or index |
| `size` (number or list[2]) | Set specific size for the tool window, otherwise the size is determined automatically |
## DCC adaptation
Use the environment variable `RIG_BUILDER_DCC` to setup the corresponding DCC before running the tool. Now `maya` and `standalone` supported.
DCC-specific integration code is implemented in `ui.py`.

## VScode support
Since v4.3.0 there is a new feature available which helps much with code editing. Now you can edit your modules' code within your favorite vscode based editor: windsurf, vscode, cursor, etc.

The preferred editor is specified in the settings file: `%USERPROFILE%\rigBuilder\settings.json`.

Just press "Edit in VSCode" and your editor will be opened.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0aa23f0d-ec63-407f-ae9c-1daf88069cff" />

In vscode, edit your module as usual but keep in mind that `@` symbol is replaced with `attr_` prefix (otherwise it's just a syntax error).

<img width="500" alt="image" src="https://github.com/user-attachments/assets/956785bd-2aa8-4982-abfc-fb7a3df53f3e" />

Also take a look at the _predef_ file (`module_predef`). It contains your runtime environment and the functions which available in your script. That's good for code completion.

![warning](https://github.com/user-attachments/assets/17af7f29-f15d-42c3-8a5a-ef516d81249c)
Don't change the first line of your module!

Once you finish with the code in vscode, just press `Ctrl-S` (or save in any way) and the code will be sent to your module in Rig Builder!

You can edit multiple modules this way, even when the module is not active in Rig Builder! That's because each file is associated with the corresponding module!

Happy coding with AI!

## Example
It's highly recommended to take a look at `example.xml` module for basic functionality and understanding how Rig Builder works.