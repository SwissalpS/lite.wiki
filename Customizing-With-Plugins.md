lite's core loads all .lua files found in data/plugins/
If there is an error loading one plugin, light will log an error and continue loading the next plugin.
There is no convention on how plugins are written and what they return. Good practice is to return a table with references to exposed methods and values.
To turn off a plugin, remove it from data/plugins/ directory. Some plugins are written in a way that they offer commands to toggle parts or all of their functionality.
There also seems not to be a way to enforce the order in which the plugins are loaded.

