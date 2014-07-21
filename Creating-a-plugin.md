To create a Cobalt plugin you will have to create at least 3 files :

* A JavaScript plugin file
* An iOs plugin file inheriting from CobaltPlugin class
* An Android plugin file inheriting from CobaltPlugin class

Then, you will have to put them in a specific folder so that you plugin can be added to your project with the plugin script.

## Creating the javascript file

A Cobalt plugin is an object that have to be added to the cobalt.plugins list with the cobalt.plugins.register() function call. 

This object **must** :

* Have a `name` key that will be used as an identifier of your plugin
* Have a `init` function that will receive options that can be defined by the developer using your plugin

This object **can** :

* Have a `handleEvent` function that will receive everything your native plugin is sending to the web. Everything that is `{ type : "plugin", name : "yourPluginName", ... }` will be received by this function.

* Add shortcuts on cobalt object to directly use some plugin functionality in the cobalt scope.

### registering to cobalt.plugins list

When your object is ready, call `cobalt.plugins.register(myPlugin)` to add your plugin to the cobalt plugin list.
This is done at page load. Then, when Cobalt will be ready, it will init your plugin as soon as possible.

### Example plugin 

This is an example plugin that does not much but shows you how to build your plugin.

    (function(cobalt){
        var plugin={
            name:"myPlugin",
            init:function(options){
                cobalt.log('initing myPlugin plugin with options', options)
                
                //create shortcuts
                cobalt.runMyPlugin=this.runMyPlugin;
                
            },
            runMyPlugin:function(callback){
                //call the native side of your plugin
                cobalt.send({ type : "plugin", name:"myPlugin", foo : "bar" }, callback)
                
            },
            handleEvent:function(data){
                cobalt.log('received native myPlugin call', data)			
            }
        };
        cobalt.plugins.register(plugin);        
    })(cobalt || {});

This plugin should be to written in a `cobalt.myPlugin.js` file, where `myPlugin` is the name of your plugin.


### passing options

Options received by the plugin can be set in the `cobalt.init` call in a `plugins` key.

For example :

    cobalt.init({
        debug : true,
        plugins : {
            myPlugin : {
                foo : "bar"
            }
        }
    });

This `coballt.init` call will call the plugin myPlugin with `init({foo : "bar"})`

