The usual _console.log_ command that you use on web sites does not work in an embedded webview.

Cobalt provides a _cobalt.log_ function that sends the log message to the native side, to add it to the IDE console.

### _**cobalt.log(message, sendToNative)**_

This function displays a message in a cobalt div and in the IDE console. It is only executed if the _debug_ boolean has been set to true in the _cobalt.init_ function. 

_**message**_ is the message to display. If it's not a String, JSON.stringify is called.

_**sendToNative**_ is a boolean which default value is true. If set to true, the log will be displayed in the native console. If set to false, the log is only written in the "cobalt_logdiv". (see below)

#### What is this cobalt_logdiv ?

If the _debug_ boolean has been set to true in the _cobalt.init_ function, a div with an id of "cobalt_divlog" is appended to the page body.

It allows you to track things more precisely than when sending to native. It's your ultra-mini firebug for your cobalt webpage ;)

Also, there is some case where you can send messages in an infinite loop : using this div with _cobalt.log("stuff", false)_ will help you debug theses cases.

### A small performances warning

Warning : Each log message represents a call to the native side. On iOS, it can cost you 60ms of delay for your next event. On other platforms, it costs a little JSON transformation in both sides. So use _cobalt.log_ wisely, and know you can disable all logs with the cobalt debug option.


<!--
## Under the Hood

This is the message sent to native side for logging

    {
        "type": "log", 
        "value": "myMessage"
    }

-->