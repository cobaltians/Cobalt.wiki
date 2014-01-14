



## advanced event usage on the web side

### _**cobalt.send(data,callback)**_

**Warning** : This function is a function that can be used to send anything as JSON to the native side.
You can use this if you want tot create your own Cobalt plugin

For common needs, use _cobalt.sendEvent()_ instead !

If you use it, the only required JSON key is "type"

If you send this ...

    { type : "myCustomType", some :"stuff" }

The nativeSide will catch this in the "onUnhandledMessage function (see [receiving events from the other side](Receiving-events) for details)