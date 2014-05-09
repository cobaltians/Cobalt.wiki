This page describe how to send events from the web side to the native side and from the differents native sides to the web side.

* [Introduction to Cobalt Events](Introduction-to-Cobalt-Events)
* [receiving events from the other side](Receiving-events)
* [Advanced event usage](Advanced-event-usage)

## Sending Events from web to native

### _**cobalt.sendEvent(name,data,callback)**_

you can send an Event to the native side using this function.

_**name**_ : this is the name of the event. use it on the native side to catch him.

_**data**_ (optionnal) : Some JSON object to send. For example : { value :"toto"}

_**callback**_ (optionnal) : A javascript function that will be called once the task have been done on the other side. It can be a javascript function or a function name that will be evaluated later.

Examples :

    // just send a "myEvent" event to the native side
    cobalt.sendEvent('myEvent'); 

    //send something with the myEvent event
    cobalt.sendEvent('myEvent',{ something : 2 }); 

    //ask for a calculation and log the result
    cobalt.sendEvent('calculate', { a : 2, b : 1, c : 345 }, function( result ){
        cobalt.log('result is ' + result )
    }); 
    //the same with a callback string
    cobalt.sendEvent('calculate', { a : 2, b : 1, c : 345 }, "myApp.showResult");



## Sending Events from iOS to the web

### _**[self sendEvent:@"name" withData:data andCallback:@"callback"];**_

you can send an Event to the web side using this function.

_**name**_ : this is the name of the event. use it on the web side to catch him.

_**data**_ (can be null) : Some JSON object to send. For example : { "key" : "value"}

_**callback**_ (can be null) : If you want the web to call you back when the event you sent is over, set a string here, and you will be able to catch this callback in _onUnhandledCallback_ (see below).

Examples :

    // just send a "myEvent" event to the web side
    [self sendEvent:@"myEvent" withData:nil andCallback:nil];

    //send a two keys JSON object to the web side in the "myEvent" event
    NSArray * data = [NSArray arrayWithObjects:
                     "myKey","my value for this key",
                     "mySecondKey", 2,
                     nil];
    [self sendEvent:@"myEvent" withData:data andCallback:nil];

    //the same event with a callback string. see below how to use it.
    [self sendEvent:@"myEvent" withData:data andCallback:@"taskFinished"];

If you add a callback, you will have to catch it in your method onUnhandledCallback:(NSString *)callback withData:(NSDictionary *)data

For Example :

    - (BOOL)onUnhandledEvent:(NSString *)event withData:(NSDictionary *)data andCallback:(NSString *)callback
    {
        if ([event isEqualToString:@"taskFinished"]) {
             //Do something once your task is finished
            if (callback && callback.length > 0) {
                //send in callback the data for make an echo
                [self sendCallback:@"callback" withData:data];
            }
            return YES;
        }
        return NO;
    }

## Sending Events from Android to the web

### _**HTMLFragment.sendEvent(String name, JSONObject data,String callback)**_

you can send an Event to the web side using this function.

_**name**_ : this is the name of the event. use it on the web side to catch him.

_**data**_ (can be null) : Some JSON object to send. For example : { "key" : "value"}

_**callback**_ (can be null) : If you want the web to call you back when the event you sent is over, set a string here, and you will be able to catch this callback in _onUnhandledCallback_ (see below).

Examples :

    // just send a "myEvent" event to the web side
    HTMLFragment.sendEvent("myEvent", null, null); 

    //send a two keys JSON object to the web side in the "myEvent" event
    JSONObject data = new JSONObject();
    data.put("myKey","my value for this key");
    data.put("mySecondKey", 2); 
    HTMLFragment.sendEvent("myEvent",data, null); 

    //the same event with a callback string. see below how to use it.
    HTMLFragment.sendEvent("myEvent", data, "taskFinished");


If you add a callback, you will have to catch it in your HTMLFragment overidden method onUnhandledCallback(String name, JSONObject data).

For Example :

    @Override
    protected boolean onUnhandledCallback(String name, JSONObject data) {
        if (name.equals("taskFinished")) {
            //Do something once your task is finished
            int myParam = data.getInt("myParam");
            doSomething(myParam);
            return true;
        }
        return false;
    }

## Under the hood

### Callback Principle 

If native sends this to the web :

    { type : "event", name : "doSomething", data : { myParam : 21154 } , callback :"taskFinished"}

When the web has finished and the user called sendCallabck, the web is answering with this :

    { type : "callback", callback : "taskFinished", data : { myResult : 42 } }

It works exactly the same in the other way (from web to native)

### When using real functions as callback 

The web side is storing thoses functions in memory and send an identifier to the other side.
When receiving this identifier in a callback, it automatically calls the function in memory