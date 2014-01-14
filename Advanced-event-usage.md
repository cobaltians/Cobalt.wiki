Previous pages described how to use basic events.

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [Sending events to the other side](Sending-events)
* [receiving events from the other side](Receiving-events)

If you want to go further and create your own JSON message structure you will have to use advanced functions.


## advanced cobalt event functions on the web side

### _**cobalt.send(data,callback)**_

**Warning** : This function is a function that can be used to send anything as JSON to the native side.
You can use this if you want tot create your own Cobalt plugin

For common needs, use _cobalt.sendEvent()_ instead !

If you use it, the only required JSON key is "type"

If you send this ...

    { type : "myCustomType", some :"stuff" }

The nativeSide will catch this in the "onUnhandledMessage function (see below for details)

### to handle custom types on the web side

TODO

## advanced events on Android

TODO

A second way can be used when you define your own type on the web side. You can override the method public boolean handleMessageSentByJavaScript(String message).

For example, you have defined a type "Location" with params :
 {type="Location, name="SetGeolocation", data = {setX= 34, setY=76}, callback="setGeolocationIsOk"}, you must parse the message send by javascript like this

    @Override
    @JavascriptInterface
    public boolean handleMessageSentByJavaScript(String message) {
        JSONObject jsonObj;		
            try {
                jsonObj = new JSONObject(message);
                if (jsonObj != null) {
                    String type = jsonObj.optString("type"); // you can use the key kJSType which defined in HTMLFragment
                    if (type.equals("Location")) {
                        String name = jsonObj.getString("name");
                        if (name.equals("SetGeolocation") {
                            String data = jsonObj.getString("data");
                            int x = data.getInt("setX");
                            int y = data.getInt("setY");
                            String callback = jsonObj.getString("callback");
                            setGeolocation(x, y, callback);
                            return true;
                        }
                    }
                }
            }
        } 
        catch (JSONException exception) {
            exception.printStackTrace();
        }		
        return super.handleMessageSentByJavaScript(message);
    }


## advanced events on iOS

TODO