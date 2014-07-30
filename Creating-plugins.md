To create a Cobalt plugin you will have to create at least 3 files :

* [A javascript plugin file](Creating-a-plugin-%3A-web-part)
* [An iOs plugin file](Creating-a-plugin-%3A-on-iOs) inheriting from CobaltPlugin class
* [An Android plugin file](Creating-a-plugin-%3A-on-Android) inheriting from CobaltPlugin class

Then, you will have to put them in a specific folder so that you plugin can be added to your project with the plugin script.

## Create your plugin for Android
After have create a new project for your plugin, import cobalt module inside. Add this module in the dependencies of your plugin module.

Then create your plugin class. She must extend CobaltAbstractPlugin.
### Code a constructor:
You must create a method getInstance with a parameter CobaltPluginWebContainer like this.

    public static CobaltAbstractPlugin getInstance(CobaltPluginWebContainer webContainer) {
        if (sInstance == null) {
            sInstance = new MyAmazingPlugin();
        }

        sInstance.addWebContainer(webContainer);

        return sInstance;
    }

### Override the method onMessage
In this method, you receive in parameters a CobaltPluginWebContainer webContainer and a JSONObject message.
You can get the activity and the fragment by webContainer.getActivity() and webContainer.getFragment().

 It'll just parse your JSONObject and execute your code. That's all.

For example, the web send to the native a event plugin with name "myAmazingPlugin". In the onMessage method, I parse the JSONObject message. Inside there is a key "action" that equals to "getCaptainAge" and a key "callback" equals to 1.
I can use sendCallback() method of my fragment to send the response to the web.

    public void onMessage(CobaltPluginWebContainer webContainer, JSONObject message) {
        CobaltFragment fragment = webContainer.getFragment();
        try {
            String action = message.getString(Cobalt.kJSAction);
            if (action.equals("getCaptainAge") {
                String callback = message.getString(Cobalt.kJSCallback);
                JSONObject resultAge = new JSONObject();
                String ageOfTheCaptain = "It's a mistery";
                resultAge.put("ageOfCaptain", ageOfTheCaptain);
                fragment.sendCallback(callback, resultAge);
            }
        catch (JSONException exception) {
            exception.printStackTrace();
        }
    }
 
If you have special permission for your plugin (like android.permission.READ_CONTACTS for example), don't miss to put it in the AndroidManifest of your plugin. 

## Add plugin iOS files to the folder XXX in your ios project

## Add plugin Android files to the folder XXX in your android project

## Add your plugin to plugins.conf

More infos on cobalt.conf

##Submit to the Cobalt Plugins repository

You've done a great plugin and want to share it to the community for reviews, glory and enhancements ?

Submit your plugins to the [Cobaltians Plugins Repository](https://github.com/cobaltians/plugins). Your plugin must be in Apache V2 Licence or compatible.
