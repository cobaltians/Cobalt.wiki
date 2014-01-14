This page describe how to receive events from the web side or from the native side

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [Sending events to the other side](Sending-events)
* [Using event callbacks](Using-event-callbacks)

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



### _**cobalt.addEventHandler(eventName,handlerFunction)**_

you can send attach an event handler to receive events sent by the native side with this function.

_**eventName**_ : this is the name of the event used to send the event on the native side.

_**handlerFunction**_ : A javascript function that will be called each time the event is received. It take two arguments : _data_ and _callback_

* _data_ is a JSON object of the data sent by the native side. it can be undefined.
* _callback_ is representing the native callback that should be called. it can be undefined too.

To call back the callback, use _**cobalt.sendCallback(callback)**_ with the received callback.

Examples :

    // just send a "myEvent" event to the native side
    cobalt.addEventHandler('myEvent', function( data ){
        cobalt.log('data sent by native side is ' + JSON.stringify(result) )
    }); 

    //the same with a callback
    cobalt.addEventHandler('myEvent', function( data , callback ){
        cobalt.log('data sent by native side is ' + JSON.stringify(result) )
        //do some stuff here and then
        cobalt.sendCobalt(callback)
    }); 


## Receive Events from the web on iOS

TODO

## Receive Events from the web on Android

On the native side, you have 2 way to catch the event send by the web.
The first method consist to use the type define in Cobalt(event, callback or ui).

A Type Event is define by some params :
* _**name**_ : the name of your event. Must be a String
* _**data**_ : the data passed in the event (can be null). Must be a JSONObject.
* _**callback**_ : the callback to send to the web (can be null). Must be a String.

A type Callback is define by :
* _**name**_ : the name of your callback. Must be a String
* _**data**_ : the data passed in the callback (can be null). Must be a JSON Object.

A type UI is define by :
* _**control**_ : the name of your control. Must be a String
* _**data**_ : the data passed in the event (can be null). Must be a JSONObject.
* _**callback**_ : the callback to send to the web (can be null). Must be a String.

Your Fragment extends HTMLFragment, for catch one of this predefine type in your app, you must override one of this method :

	
	@Override
	protected boolean onUnhandledEvent(String name, JSONObject data,
			String callback) {
	return false;	
	}

	@Override
	protected boolean onUnhandledUi(String control, JSONObject data,
			String callback) {
	return false;	
	}

	@Override
	protected boolean onUnhandledCallback(String name, JSONObject data) {
	return false;
	}

Example :

      //Catch an event type callback "callbackIsReturn"
      @Override
	protected boolean onUnhandledCallback(String name, JSONObject data) {
		if(name.equals("callbackIsReturn")) {
                       doSomething();
                       return true;
                }
                return false;
	}

     //Catch the same event with data who contains a key "BoolToCallback" and a boolean  
     @Override
     protected boolean onUnhandledCallback(String name, JSONObject data) {
		if(name.equals("callbackIsReturn")){
                       boolean boolInData;
                       boolInData= data.getBoolean("boolToCallback");
                       doSomethingWithBoolean(boolInData);
                       return true;
                }
                return false;
	}

The second way is use when you  define your own type on the web side. You can override the method public boolean handleMessageSentByJavaScript(String message).

For example, you have define a type "Location" with params {name="SetGeolocation", data = {setX= 34, setY=76}, callback="setGeolocationIsOk"}, you must parse the message send by javascript like this

        @Override
	@JavascriptInterface
	public boolean handleMessageSentByJavaScript(String message) {
		JSONObject jsonObj;
		
		try {
			jsonObj = new JSONObject(message);
			if (jsonObj != null) {
				String type = jsonObj.getString("Location");
				if (type.equals("SetGeolocation")) {
                                        String data = jsonObj.getString("data");
                                        int x = data.getInt("setX");
                                        int y = data.getInt("setY");
                                        String callback = jsonObj.getString("callback");
					doSomething(x, y, callback);
					return true;
					}
				}
			}
		} 
		catch (JSONException exception) {
			exception.printStackTrace();
		}		
		return super.handleMessageSentByJavaScript(message);
	}