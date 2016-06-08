
_(For information on plugins to the admin user interface, see the [relevant admin-ui docs](https://github.com/OptimalBPM/of-admin/wiki/Plugins) )_

OF manages its plugins centrally, in the Plugins-class. 
The plugin-class is responsible for handling all aspects of the plugins, like loading, initialisation and control.

It is also meant to enable system to fail more gracefully. If, for example, a plugin raises unexpected errors it, and its dependent plugins, will not be loaded further, enabling the core system to start anyway and provide information and ways to solve most problems.

# Hooks

An important feature of the Optimal Framework plugins is its hook system.

Hooks are basically centrally organised callbacks, that are called if they are defined.

It has a callHook()-function:
`plugins.call_hook(self, _hook_name, **kwargs)`

The only thing the plugin has to do, is to implements the function it in its hooks.py. Or whatever it chooses to call the hook file, that is defined in the [hooks_module](https://github.com/OptimalBPM/of-admin/blob/master/definitions.json#L7)-setting.



##Defining hooks

Actually, you do not have to define hooks in the backend, you just call them and the plugin management handles if it is implemented anywhere. 
_This is a distinct difference from for example the admin UI plugin frontend, where the plugins are defined in the definitions. This because the introspection features are a bit more difficult to handle there, and because it is typescript._

This means that calling a hook is just:
```python
plugins.call_hook("my_hook_name", argument1, .. , argumentN)
```

And if any plugin has implemented a function called "my_hook_name" in its hooks-file, that function will be called.

So this call:
```python
plugins.call_hook("my_hook_name", "Text1", "Text2")
```

..will, if defined in the hooks file, cause this function:
```python
def my_hook_name(firstpart, lastpart):
   print("My hook wrote " + firstpart + " and " + lastpart + "!")
```

..to be called, producing the following output:
```
My hook wrote Text1 and Text2!
```

Here is an example of how an actual hook may look, this is [the hook](https://github.com/OptimalBPM/of-admin/blob/master/hooks.py) that adds the [administrative backend](https://github.com/OptimalBPM/of-admin/blob/master/lib/admin.py) to the broker, and it even also calls its own hooks, hooks implemented by plugins that want to add to the OF backend after the OF admin plugin has been initiated:
```python
from .lib.admin import CherryPyAdmin


def init_web(_broker_scope):
    # Initialize admin user interface /admin
    _broker_scope["web_root"].admin = CherryPyAdmin(_process_id=_broker_scope["web_root"].process_id,
                                                    _address=_broker_scope["address"],
                                                    _stop_broker=_broker_scope["stop_broker"],
                                                    _root_object=_broker_scope["web_root"],
                                                    _web_config=_broker_scope["web_config"],
                                                    _plugins=_broker_scope["plugins"].plugins)

    # Call our own hooks
    _broker_scope["plugins"].call_hook("after_admin_ui", _broker_scope = _broker_scope,
                                       _admin_object = _broker_scope["web_root"].admin)
```


# API extensions 

To extend the API, one simply create one or more class, add some decorators and then place those somewhere, perhaps on the web root as being done with the admin interface above.
 
The base of the Optimal Framework is the very intuitive CherryPy web framework, and with CherryPy, the class structure becomes the backend structure. For example, "save" is just a function in the CherryPyNode class, and as the CherryPyNode class is in a property of the CherryPyBroker class mounted at `/`, it ends up as `node/save`. And as this can be done dynamically, there are great possibilities, only limited by the architectural limits of Python, of which there are very few.

## Example

The admin interface backend above is a bit too much for an example, so here is an easier one:

1. The class declaration

```python
```




