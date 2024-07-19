# Rig Builder
Rig Builder is a flexible and extendable UI maker for your Python scripts. The tool can be used in any DCC which supports Qt.

<img src="https://github.com/user-attachments/assets/e2bad3a6-24a1-4404-b8d5-d9e2f7203f20" width=1000>

## How to run
Add *rigBuilder* folder to your script path and run the following:
```python
import rigBuilder
rigBuilder.mainWindow.show() 
```
## The Basics
The main working element is a module. The module is a container with attributes and executable Python code.
Modules can be hierarchically linked. Data is stored in attributes. Attribute is a field that contains json-compatible data:
* Numbers  -  `12, 3.14, -0.123`
* Strings  -  `Hello world!`
* Lists  -  `[This, list, [1,2,3]]`
* Dictionaries  -  `{a: 1, b: 2, list:[1,2,3]}`

The attributes store all the information about the corresponding widget. By transmitting such information, connections are implemented.

Modules are launched sequentially from top to bottom in the hierarchy, starting from the current module. In the module code, its own attributes are available as variables with `@` prefix.

There are three kinds of variables for each attribute:
* Default value (`@`).<br>
  Attribute name prefixed with `@`: `@input`, `@curve`.<br> 
  This is the value the widget represents.
* Full attribute data (`@_data`).<br>
  `@input_data`, `@curve_data`.<br>
  By changing this data, you can edit the behavior of the widget. 
* Attribute value setting function (`@set`) <br>
  `@set_input(3)`, `@set_list([1,2,3,4])`<br>
  This sets the default value of the attribute.

## References
When saved, the module contains all its children recursively, so it's safe to transfer the topmost module only. Each saved module has its own unique id (uuid), which is used in reference resolving when the module is loading. 
By default, when a module with uuid is loading, it tries to update its own data by finding the reference module in the following sequence:
* Search module with the same uuid in local path.
* If not found, search in server path.
* If not found, load from the current file.
                                              
You can change the loading behavior in the Module Selector (when TAB pressed). 

<img src="https://github.com/user-attachments/assets/bcde040f-c91e-4a30-bfc6-d1ab7c431261" width=400>

This approach allows you to work on modules (locally) and at the same time not have problems with existing modules on server.

**The modules are identified by their uuid, so you can place the files as you want and even rename them. Just make sure you don't change uuid, otherwise you may lose references.**
  
## Connections
Module attributes can be connected to each other. You can connect either to the parent attributes or the neighbor modules' attributes in any nesting. 
Thus, any parent module can always be considered completely independent (since no child can communicate with attributes above the parent). 
Only attributes with the same widget type can be connected. Connections are bidirectional, so you can change either end of the connection.

## Expressions
Each attribute can have a python expression attached to it, which is evaluated at the following steps.
* When you click the module in the UI and the module is loading.
* Just before the running of the module.

To setup the expression click `Edit expression` in the attribute's context menu (its name).
The following variables available within the expression.

| Variable | Description |
| -- | -- |
| `module` | Current module accessor |
|`ch` | Attribute accessor | 
| `value` | Current value of the attribute, you should modify it in the script |
| `data` | The attribute's full data, you can modify it directly |

So, expressions can do anything you like: read other attributes, provide additional context for other widgets, etc.

**Make sure that connections are always override the expression result in case you have both!**

## Representation of the module
![module representation](https://user-images.githubusercontent.com/9614751/187194450-2c509e82-cb81-444d-b449-ed976985c654.png)

## Writing code
In general, the code is written in a usual way, except that you can use attribute variables with `@` notation like `@set_output(@input * 2)`
In addition, several predefined variables and functions are available:

| Variable | Description |
| -- | -- |
| `module` | Current module accessor |
| `Module` | Runtime module creator |
|`ch/chset` | Generic attribute accessors |
|`copyJson` |	Fast copy json-compatible data |
|`error/warning`  |	Error and warning in the log |
| `exit` | Exit the currently executing module |
| `beginProgress/stepProgress/endProgress` | Can be used for long tasks to indicate their progress |
|`evaluateBezierCurve` |	For curve widget. Evaluate point on bezier f(@curve, param) => [x, y] |
|`evaluateBezierCurveFromX`  |	For curve widget. Find such point P(x, y), that P.x = param, f(@curve, param) => [x, y] |

Use `widgets.py/WidgetsAPI` variable to add custom widgets functions.
Also check `modules/example.xml` module for basic functionality.

## Runtime modules
Modules can be created in scripts during their evaluation with `Module` class.
```python
mleg = Module("biped/leg") # can be absolute/relative path or uid
mleg.attr.name.set("l_leg")
mleg.attr.joint1.set("l_leg_1_joint")
mleg.run()

# setting attributes can be even simpler
mleg.attr.name = "l_leg"
```
You can also access the currently executing module with `module` variable.
```python
p = module.parent()
p.attr.input.set(5)
p.child("someChild").attr.name.set("arm")
```
So `@` notation is actually a shortcut for `module.attr.your_attr` set and get functions.

Runtime modules have the following functions.
| Function| Description |
| -- | -- |
|`child` | Get a child either by its index or name |
|`children` | Get children as list|
|`mute/unmute/muted` | Muted modules are not executed indirectly (only by Run button or with `Module.run`) |
| `name` | Get the module's name |
| `ch/chset`| Attribute accessors for the module, see below |
| `parent` | Get a parent module |
| `path` |  Get a path, aka `/root/child/other/.../currentModule`|
| `run` | Execute the module, return its locals |
| `glob` | See below |

## Generic attribute accessors
You can use generic `ch` and `chset` functions for working with attributes. They support setting data keys as well as default values.
```python
v = ch("/input") # get the current module's input attribute
chset("../out", v) # set the value to the parent's out attribute

v = ch("/lst") # get list's items, default value
chset("../child/combo", v, "items") # set comboBox's items key
```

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

If you want to create new attribute widget, you need to define a class derived from `TemplateWidget` (defined in `widgets.py`).
For this class, you need to implement two functions:
* `getJsonData()`<br>
  The function should return the state of the widget in json format, where the key "default" must point to another key, which will be the default value for the attribute.<br>
  For example: `{"text": "hello world", "default": "text"}`
  
* `setJsonData(data)`<br>
  The function should set the widget to match data.
  By executing `setJsonData(getJsonData())` the widget must guarantee that the state is not changed.

Any changes in the state of the widget must emit `somethingChanged` signal of the base class. For example, `stateChanged`, `textChanged`, and other signals must call `self.somethingChanged.emit()`. Thus, working with the interface the tool receives all registered changes of the widget and saves the json state to the corresponding attribute of the module.

In `widgets.py` you need to register the name of the created widget in the `TemplateWidgets` variable.

Below is an example of custom checkBox widget. Notice the class name and the implementation of the two main methods `getJsonData` and `setJsonData`.
```python
class CheckBoxTemplateWidget(TemplateWidget):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        layout = QVBoxLayout()
        self.setLayout(layout)
        layout.setContentsMargins(QMargins())

        self.checkBox = QCheckBox()
        self.checkBox.stateChanged.connect(self.somethingChanged)
        layout.addWidget(self.checkBox)
    
    def getDefaultData(self): # this can also be overridden to display generic value for this widget
        return {"checked": False, "default": "checked"}

    def getJsonData(self):
        return {"checked": self.checkBox.isChecked(), "default": "checked"}

    def setJsonData(self, value):
        self.checkBox.setChecked(value["checked"])
```

## Module as a tool
Each module can be run in a separate window.
```python
import rigBuilder
rigBuilder.RigBuilderTool("Tools/ExportBindPose.xml").show() # path can be relative, absolute or specified by uid
```
`RigBuilderTool` supports the following keyword arguments.
| Argument | Description |
| -- |--|
| `child` (int or str) | Selects the corresponding child by its name or index |
| `size` (number or list[2]) | Set specific size for the tool window, otherwise the size is determined automatically |
## DCC adaptation
Use the environment variable `RIG_BUILDER_DCC` to setup the corresponding DCC before running the tool. Now `maya` and `standalone` supported.
Don't forget to implement DCC specific functions inside `widgets.py`.
