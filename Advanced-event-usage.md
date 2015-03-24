Previous pages describes how to use basic events.

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [Sending events to the other side](Sending-events)
* [receiving events from the other side](Receiving-events)
* [Web Lifecycle Events](Cobalt-Web-Lifecycle-Events)

If you want to go further and create your own JSON message structure, you will have to use some advanced functions.


## advanced event functions on the web side

### _**cobalt.send(data,callback)**_

**Warning** : This function is a function that can be used to send anything as JSON to the native side.
You can use it if you want to create your own Cobalt plugin.

For common needs, use _cobalt.sendEvent()_ instead !

If you use it, the only required JSON key is "type"

If you send this ...

    { type : "myCustomType", some :"stuff" }

The nativeSide will catch this in the "onUnhandledMessage function (see below for details)

### to handle custom types on the web side

The current way to catch unhandled events or unknown messages sent by the native side is to override the `cobalt.adapter.handleUnknown` method which by default only logs the received JSON or string.

Add this after cobalt.init call.

    cobalt.adapter.handleUnknown=function(stuff){ 
        //handle custom stuff sent by native here.
        //it can be anything : a string, a json, an array, ... 
    }

Most of the time, using events is better and simpler.

## advanced events on Android

###catching message

When the web is sending you a message that is neither an event nor a callback, you will catch it here, in onUnhandledMessage.

onUnhandledMessage receives only one parameter, a JSONObject message.

For example, you have defined a type "Location" with params :
 {type="Location, name="SetGeolocation", data = {setX= 34, setY=76}, callback="setGeolocationIsOk"}, you must parse the message sent by javascript like this

    @Override
    protected void onUnhandledMessage(JSONObject message) {		
            try {
                if (message != null) {
                    String type = jsonObj.optString("type"); // you can use the key Cobalt.kJSType which defined in Cobalt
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
    }

Every events, that aren't caught in CobaltFragment, are received in this function.

###sending message

To send an arbitrary JSON object to the web, you can use this function :

#### _**CobaltFragment.sendMessage(JSONObject jsonObj)**_
You can send a message that contains a JSONObject to the web with this function.

_**jsonObj**_ : This is a JSONObject to send.

Example : 

    JSONObject message = new JSONObject();
    message.put("key1","value1");
    message.put("key2","value2");
    sendMessage(message);

Be careful about the key's name. Cobalt already uses some keys like type, event, data or callback.

## advanced events on iOS

###catching message

When the web is sending you a message that is neither an event nor a callback, you will catch it here, in onUnhandledMessage.

onUnhandledMessage receives only one parameter, a NSDictionary message.

    - (BOOL)onUnhandledMessage:(NSDictionary *)message
    {
        //do something that is not defined in Cobalt yet
        return NO;
    }

Every events, that aren't caught in onUnhandledEvent and onUnhandledCallback, are received in this function.

###sending message

To send something weird to the web, you can use this function :

#### _**[self sendMessage:(NSDictionary *)];**_

You can send a message that contains a NSDictionary containing JSON to the web with this function.

Example : 

    NSDictionary *myMessage = @{@"key1" : @"value1", @"key2" : @"value2"};
    [self sendMessage:myMessage];

Be careful about the key's name in NSDictionary. Cobalt already uses some keys like type, event, data or callback.