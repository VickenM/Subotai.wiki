# Creating Nodes

In general, nodes inherit from one of three base classes: EventNode, ComputeNode and ParamNode
* ComputeNode: inherit from this for a standard 'computable' node. You must implement the compute method.
* EventNode: inherit from this when creating a node that can be triggered externally (hotkey event, file watcher event, button press, etc).
* ParamNode: inherit form this to create a new *parameter* node. Parameter nodes don't have input/output event plugs, they simply are used to supply a value.

> **_NOTE:_**  Some nodes directly inherit from the BaseNode, such as intToStr, which does not have input/output event plugs and is used to 'cast' Integer values to Strings. 

Example
-------

First import the classes used. The Node will be a *ComputeNode* with some string parameters. 

```
from eventnodes.base import ComputeNode
from eventnodes.params import StringParam
from eventnodes.signal import Signal, INPUT_PLUG, OUTPUT_PLUG
```

Next up, let's create the actual node 

```
class MyNode(ComputeNode):
    type = 'MyNode'
    categories = ['examples']
    description = """A simple node for demonstration purposes"""
```

Notice the attributes defined:
* type: the type of the node that will be displayed in the UI
* categories: which categories in the toolbox/menu to add the node in
* description: a description of the node to help users. you can use markdown for formatting.

Next we can define the constructor

```
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

        self.signals.append(Signal(node=self, name='event', pluggable=INPUT_PLUG))
        self.signals.append(Signal(node=self, name='event', pluggable=OUTPUT_PLUG))

        self.params.append(StringParam(name='name', value='', pluggable=PARAM | INPUT_PLUG))
        self.params.append(StringParam(name='output', value='', pluggable=PARAM | OUTPUT_PLUG))
```

Here we're defining two events plugs. Both are named 'event' but notice one is an *INPUT_PLUG* and the other *OUTPUT_PLUG*.

Similarly, two StringParams are defined. The StringParams also are set as *PARAM*. This means they can have a value set directly without an input. The interface for setting the param value is in the *parameters* panel when you select the node. 

Finally, let's define the *compute* method, which is required to do.

```
    @ComputeNode.Decorators.show_ui_computation
    @Slot()
    def compute(self):
        event = self.get_first_signal('event', pluggable=OUTPUT_PLUG)
        name = self.get_first_param('name')
        output = self.get_first_param('output')

        output.value = 'Hello {}. I am Subotai! Thief and archer. I am Hyrkanian. The Great Order of Kurlit.'.format(name.value)

        event.emit_event()
```

Create the following folder structure:
```
c:/temp/my-custom-nodes/
|-- modules/
|-- nodes/
|   |-- _init_.py
```
Save the file node file as mynode.py and put it in the nodes/ folder
(The modules/ folder is used for any 3rd party dependencies your node may rely on, such as packages from PyPI. You can pip install --target=... to the modules/ folder)

set the environment variable *SUBOTAI-ADDONS* to the folder you just created
```
set SUBOTAI-ADDON=c:/temp/my-custom-nodes/
```

When you start *Subotai* you'll now have the new node in your interface

![](https://github.com/VickenM/Subotai/blob/master/resources/mynode-1.png)


Create the following nodes and connections. Note you can fill in the *name* String parameter field on the right Parameters panel

![](https://github.com/VickenM/Subotai/blob/master/resources/mynode-2.png)


With MyNode still selected, press the green run button on the top menubar or press spacebar to execute the nodes. You should see the message in your console/command prompt window

![](https://github.com/VickenM/Subotai/blob/master/resources/mynode-3.png)


Finally, you can connect a StringParameter node into the *name* input plug, to supply a different input value. Rerun MyNode the same way as before to see the change

![](https://github.com/VickenM/Subotai/blob/master/resources/mynode-4.png)


