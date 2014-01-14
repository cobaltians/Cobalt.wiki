This page describe how to receive events from the web side or from the native side

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [Sending events to the other side](Sending-events)
* [Using event callbacks](Using-event-callbacks)
* [Advanced event usage](Advanced-event-usage)

## Receiving Events on the web side

There is two way of receiving events on the web side :

* during the cobalt init step, with the init function
* by attaching an event handler after it, whenever you like

### _**cobalt.init(options)**_

When calling cobalt.init, you can add the _events_ option to automatically bind multiple events handlers.

_**events**_ is a key/value object where each key is the event name and each value should be the function to call when the event is received. this function takes two arguments : _data_ and _callback_

* _data_ is a JSON object of the data sent by the native side. it can be undefined.
* _callback_ is representing the native callback that should be called. it can be undefined too.

This example adds a handler to the "sayHello" event, and display the value sent in data :

    cobalt.init({
        debug:true,
        events:{
            "sayHello": function(data){
                   body.innerHTML="Hello from ios : "+data.value;
            }
        }
    });

To call back the callback, use _**cobalt.sendCallback(callback)**_ with the received callback.

This other example sends back a result to the native side when the event "multiply" is sent :

    cobalt.init({
        debug:true,
        events:{
            "sayHello": function(data){
                   body.innerHTML="Hello from ios : "+data.value;
            },
            "multiply": function(data, callback){
                   var result = data.a * data.b
                   cobalt.sendCallback(callback, { result : result })
            }
        }
    });



### _**cobalt.addEventListener(eventName,handlerFunction)**_

you can send attach an event handler to receive events sent by the native side with this function.

_**eventName**_ : this is the name of the event used to send the event on the native side.

_**handlerFunction**_ : A javascript function that will be called each time the event is received. It take two arguments : _data_ and _callback_

* _data_ is a JSON object of the data sent by the native side. it can be undefined.
* _callback_ is representing the native callback that should be called. it can be undefined too.

To call back the callback, use _**cobalt.sendCallback(callback)**_ with the received callback.

Examples :

    // just send a "myEvent" event to the native side
    cobalt.addEventListener('myEvent', function( data ){
        cobalt.log('data sent by native side is ' + JSON.stringify(result) )
    }); 

    //the same with a callback
    cobalt.addEventListener('myEvent', function( data , callback ){
        cobalt.log('data sent by native side is ' + JSON.stringify(result) )
        //do some stuff here and then
        cobalt.sendCallback(callback)
    }); 

### using callbacks

To call the callback, and warn the native side, use _**cobalt.sendCallback(callback)**_ with the received callback.

You can also add a _data_ parameter to send values back to the native side.

Here is an example :

    cobalt.addEventListener("multiply", function(data, callback){
        var result = data.a * data.b
        cobalt.sendCallback(callback, { result : result })
    });


**Warning** : This doesn't really "add" a handler, it sets it. If a handler already exist for the eventName you specified, it will be overwritten.

There is also a _cobalt.removeEventHandler(eventName)_ method if you need it. it should work the way you think it is.

## Receive Events from the web on iOS

TODO

## Receive Events from the web on Android

When you create your Fragment extends HTMLFragment, you must override some methods for catch event send by javascript.
 * 2 for predefined type :
     + onUnhandledEvent;
     + onUnhandledCallback.
     
 * 1 for get the message contains an error in the parsing of your event :
     + onUnhandledMessage.

### _**Catch your event with the predefined type**_

On the native side, you have 2 way to catch the event send by the web.
The first method consist to use the type defined in Cobalt(event or callback).

A Type Event is defined by some params :
* _**name**_ (String): the name of your event.
* _**data**_ (JSONObject): the data passed in the event (can be null).
* _**callback**_ (String): the callback to send to the web (can be null).

A type Callback is defined by :
* _**name**_ (String): the name of your callback.
* _**data**_ (JSONObject): the data passed in the callback (can be null).

Your Fragment extends HTMLFragment, for catch one of this predefine type in your app, you must override one of this method :

	
	@Override
	protected boolean onUnhandledEvent(String event, JSONObject data, String callback) {
	     return false;	
	}

	@Override
	protected boolean onUnhandledCallback(String callback, JSONObject data) {
	     return false;
	}

Example :

    //Catch a type callback "callbackIsReturn"
    @Override
    protected boolean onUnhandledCallback(String callback, JSONObject data) {
        if(callback.equals("callbackIsReturn")) {
            doSomething();
            return true;
        }
        return false;
    }

    //Catch the same type with data which contains a key "BoolToCallback" and a boolean  
    @Override
    protected boolean onUnhandledCallback(String callback, JSONObject data) {
        if(callback.equals("callbackIsReturn")) {
            boolean boolInData;
            boolInData = data.getBoolean("boolToCallback");
            doSomethingWithBoolean(boolInData);
            return true;
        }
        return false;
    }

### _**Get the error**_

If you have some error in the parsing of the message send by javascript, you can see it by override this method

    @Override
    protected void onUnhandledMessage(JSONObject message) {
		
    }

example :

    @Override
    protected void onUnhandledMessage(JSONObject message) {
        Log.e(getClass().getSimpleName(), "ERROR : CANNOT HANDLE MESSAGE : " + message);	
    }


### _**HTMLFragment.sendCallback(String callback, JSONObject data)**_

you can send a callback to the web side using this function.

_**callback**_ : this is the name of the callback. Use it on the web side to catch him.

_**data**_ (can be null) : Some JSON object to send. For example : { value :"toto"}

The web side have to call it back (see below for web sides).

The [Sending events to the other side](Sending-events) page explains the basics of using it.
Examples :

    // Send a callback to the web
    HTMLFragment.sendCallback("callbackIsReturn", null);

    // Send the same with data { myParam = 21154 }
    JSONObject data = new JSONObject();
    data.put("myParam", 21154);
    HTMLFragment.sendCallback("callbackIsReturn", data);

The [Receiving events from the other side](Receiving-events) page explains the basics of using it.
### _**Advanced solution**_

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