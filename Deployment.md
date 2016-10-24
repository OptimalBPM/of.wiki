There are several ways to deploy an Optimal Framework-based application, but the primary way it using setup files and install repositories.

## The setup file

A setup file is basically a json-file that defines what and where to install.

```json
{
  "install_location": "~/of/",
  "plugins_folder": "~/of/plugins",
  "plugins": {
    "admin": {
      "url": "https://github.com/OptimalBPM/of-admin.git",
      "branch": "main"
    }
  }
}
```

In a OF-application, that means:
### Install location
Where to put the installation, typically `~of` or `%USERPROFILE%`.
The application installation is typically not that many files, there are initialisation and management scripts.
Also, the base configuration is put here, i.e. the [`config.json`](https://github.com/OptimalBPM/of/wiki/Configuration) file. 

### Plugins folder 
Where to put the plugins if not in the `installLocation/plugins`-folder.
They may take quite a lot of disk space, also they need to be writeable by the application for it to be able to update itself.


### Plugins
An application in OF is typically a plugin(https://github.com/OptimalBPM/of/wiki/Plugins
), and in the plugins dictionary, they are listed by their registered identifier, in this case we are looking at the of-admin plugin. 
This will cause the setup to install the of-admin plugin (the Optimal Framework admin interface):

```json
  "plugins": {
    "admin": {
      "url": "https://github.com/OptimalBPM/of-admin.git",
      "branch": "main"
    }
  }
```
The `url` is the URL of the git-repository of the plugin. 
It is also possible to specify a branch via the`branch`-property.

## Plugin installation

what actually happens when the installer first installs the plugin, is that it clones the git repository.
There are a number of advantages to using GIT, a VCS, from a setup perspective:
* safe, hashes are always made and verified
* flexible, easy to change into using any branch or commit
* a nice way to integrate plugin development and deployment, no intermediary steps
* updating is just a git command







