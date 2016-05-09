
# Central management

OF manages its plugins centrally, in basically the same way on the frontend as the client.

The plugins-class implementations are, responsible for handling all aspects of the plugins, like loading, initialisation and control.

It is also meant to enable system to fail more gracefully. If, for example, a plugin raises unexpected errors it, and its dependent plugins, will not be loaded further, enabling the core system to start anyway and provide information and ways to solve most problems.

# Hooks

An important feature of the Optimal Framework plugin is its hook system.

Hooks are basically centrally organised callbacks, that are called if they are defined.
For example, if an admin UI plugin wants to add menu items, it implements a function called initMenu in its hooks.ts. If a backend plugin do, it implements it in its hooks.py.

## Admin UI 
_(Note: This section describes functionality under development)_

In the admin UI callbacks are implemented in the `plugins` service.
It has a callHook()-function:
`plugins.callHook(hookName, param1, param2...)`

If that function is called, the plugins class loops all registered plugins that has an "init"-function defined in their hooks.ts (and isn't marked "failed" because of some earlier error).

### Example

 of how hooks are called: 

`plugins.callHook("init",app, $routeProvider)`

And this would be an example of how a typical hooks.ts implementation would perhaps look:

```js

import {ProcessController} from "process/controllers/process"
import {VerticalDraggableMenuController} from "process/controllers/verticalDraggableMenuController"
import {process} from "process/directives/process"
import {control} from "process/directives/control"
import {verticalDraggableMenu} from "process/directives/verticalDraggableMenu"
export function init(app, $routeProvider){
    // Register controllers
    app.controller("ProcessController", ["$scope","$http","$q","$timeout", ProcessController]);
    app.controller("ControlController", ["$scope","$http","$cookies","$interval", ControlController]);
    app.controller("VerticalDraggableMenuController", ["$scope","$timeout", VerticalDraggableMenuController]);
    // Register directives
    app.directive("process", process);
    app.directive("control", control);
    app.directive("verticalDraggableMenu", verticalDraggableMenu);
	// Register routes
    $routeProvider.when("/process", {"templateUrl": "process/views/process.html"})
        .when("/control", {"templateUrl": "process/views/control.html"})
​
​
};
​
```

### Available hooks

####init(app, $routeProvider)
Init is called when the admin ui application is initialised.


```js

import {SomeController} from "myplugin/controllers/someController"
import {some} from "myplugin/directives/some"
export function init(app, $routeProvider){
    // Register controllers
    app.controller("SomeController", ["$scope","$http","$q","$timeout", SomeController]);
    // Register directives
    app.directive("some", some);
    // Register routes (chained)
    $routeProvider.when("/some", {"templateUrl": "some/views/some.html"})
        .when("/someOther", {"templateUrl": "process/views/someOther.html"})
​
};
​
```

####initMenus(menus)**
InitMenu is called when the admin ui menu is initialised. menus is an array of dicts with subitems and so on.

```ts
export function initMenus(menus){
    menus.append({"caption": "control", "path";"/admin/control"})
}
```

## Backend

In the backend callbacks are implemented in the `plugins` class.
It has a callHook()-function:
`plugins.call_hook(self, _hook_name, **kwargs)`

