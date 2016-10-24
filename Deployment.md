There are several ways to deploy an Optimal Framework-based application, but the primary way it using setup files and install repositories.

## The setup file

A setup file is basically a json-file that defines what and where to install.
In a OF-application, that means:
### Install location
Where to put the installation, typically `~of` or `%USERPROFILE%`.
The application installation is typically not that many files, there are initialisation and management scripts.
Also, the base configuration is put here, i.e. the [`config.json`](https://github.com/OptimalBPM/of/wiki/Configuration) file. 

### Plugin location 
Where to put the plugins if not in the `installLocation/plugins`-folder.
They may take quite a lot of disk space, also they need to be writeable by the application for it to be able to update itself.



