## Typical problems

Any build problems will be shown in the console output of Jenkins logs

### Jenkins fails to build

The maven goal is not set or
Java is not set
The SCm source is not set

### Fails to build, java tool jar not found

Possibly the version of java is incorrect. Try different version

### The node is offline, and shows error

Jenkins is unable to communicate with the node

### Jenkins master shows no permission to write to Node

The user account does not own the data folder in the node

### Plugins error

Update the plugin or disable it

To update, Manage Plugins-> Installed Plugins --> Advanced --> Update or upload
