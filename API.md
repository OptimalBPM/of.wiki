The Base API of Optimal Framework contains of authentication, plugin management and access to the node tree.

# Broker
The broker is the main server side script of OF. It presents the following API for peers that wish to connect to it.
##Register

To register as a peer, or basically log in, the this function is called.
It takes a JSON structure that adheres to the [register schema](https://github.com/OptimalBPM/of/blob/master/schemas/register.json).

An example would be:
```js
   {
        "credentials": {
            "usernamePassword": {
                "username": "test_user",
                "password": "test_password"
            }
        },
        "environment": get_environment_data(),
        "peerType": "admin",
        "address": null
    };
```

The get_environment_data() call is just a function that return general information about the operating environment of the peer. If it is a browser peer it perhaps is information on the browser version and so on, if it is a Python-based it may be globals and Python versions.

https://github.com/OptimalBPM/of/blob/master/broker/cherrypy_api/broker.py

https://github.com/OptimalBPM/of/blob/master/broker/cherrypy_api/node.py
