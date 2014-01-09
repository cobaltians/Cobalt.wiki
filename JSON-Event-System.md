Cobalt uses [JSON](http://www.json.org/) to communicate between native and web.
You can pass any combination of Objects, Arrays, Strings, Booleans and Numbers that you like.

On the native side Cobalt Events take as arguments the nearest type possible to JSON : "dict"  type on iOS, JSONObject in Java.

Every events can define a callback : a function that will be called once the other side has executed the task. This is very useful to get an asynchronous result from the other side !

## How do I use events in my web pages ?



### receiving events

There is two way to add an event handler on the web side : during the initialisation of cobalt or using _bind_ after that.

