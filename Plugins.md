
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

