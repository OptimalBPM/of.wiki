
(For information on plugins to the admin user interface, see the [relevant admin-ui docs](https://github.com/OptimalBPM/of-admin/wiki/Plugins) )
OF manages its plugins centrally. 
The plugins-class implementations are, responsible for handling all aspects of the plugins, like loading, initialisation and control.

It is also meant to enable system to fail more gracefully. If, for example, a plugin raises unexpected errors it, and its dependent plugins, will not be loaded further, enabling the core system to start anyway and provide information and ways to solve most problems.

# Hooks

An important feature of the Optimal Framework plugin is its hook system.

Hooks are basically centrally organised callbacks, that are called if they are defined.
For example, if an admin UI plugin wants to add menu items, it implements a function called initMenu in its hooks.ts. If a backend plugin do, it implements it in its hooks.py.

## Backend

In the backend callbacks are implemented in the `plugins` class.
It has a callHook()-function:
`plugins.call_hook(self, _hook_name, **kwargs)`
