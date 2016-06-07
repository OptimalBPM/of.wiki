The configuration of the broker is almost completely done in the database, as with all Optimal Framework peers it stores its configuration in its node.

However, there are some settings that affect the startup of the system, and are therefore in a config file in the Optimal Framework application folder.

There are some things that the broker needs to know:
* Its peer address; This is to separate it from other peers and get the database stored settings.
* Information on the MongoDB backend; In the "database" section, the name of the database, credentials and so forth are stored.
* Logging; What should be logged (default is "information") and to where. If, for example, the broker won't start, one may want to enable the debug-level. This setting *could* be stored in the database, but if the broker doesn't start properly, there might not be a connection to the database, so that setting might be both unavailable and perhaps impractical to set without a UI. However, it might be so that the file setting, if set takes precedence.

This is how the default file looks.
```js
{
  "broker": {
    "address": "broker01",
    "pluginFolder": "~/optimalframework/plugins",
    "database": {
      "databaseName": "test_of"
    },
    "logging": {
      "severityLevel": "debug",
      "databaseLevel": "information"
    }
  }
}
```

Actually, the broker could have defaults for all these settings, except for the peer address.
Because the most basic use case is:
* that OF just runs against a local MongoDB instance without any authentication
* the plugin folder is a folder called "plugins" in the application home folder, which in turn is at "~/optimalframework".

# Sections
## address
The peer address, or peer name of the broker, an example would be "broker01", as above.


## database
The database section hold settings that pertains to the database backend, server name, and credentials.

## logging:



### Severity levels
`debug` = Debugging message  
`info` = Informational message  
`warning` = A warning  
`alert` = Action must be taken immediately  
`user` = A user error or error that can be corrected by the user  
`error` = A problem but doesn't stop execution  
`fatal` = A problem that causes something to stop functioning  

### Event categories

`notification`: A notification

### Error categories
`internal`: An internal error, likely a bug in the system  
`invalid`: A validation error, some information failed to validate, invalid reference  
`communication`: A communications error  
`service`: A service level error, such as a failure to start or configuration errors  
`resource`: A resource error indicating a lack of memory, space or time/cpu or other resource  
`right`: A security related error, insufficient rights  
`permission`: A security related error, insufficient permissions 
`uncategorized` = Uncategorized error  
### Node change categories
`add` Something was added  
`remove` Something was removed  
`change` Something was changed  

### Attack categories
`probe` The system considers itself being probed  
`dos` The system considers itself being under a denial-of-service attack  
`breakin` The system considers itself being broken in to  