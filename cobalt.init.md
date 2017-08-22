cobalt.init is the only mandatory function you will need to call to create a cobalt app.

It should be executed as soon as the dom is ready. Not all cobalt functions called before the cobalt.init will work.

See the [web setup](Web-Setup) page for where to call it.

### _**cobalt.init(options)**_

**options** is an optional key/value javascript object where every key is optional. That's why it is called "options". great.

Here is what you can add into **options** :

_**debug**_ : Boolean that allows [debugging on device](Debugging-on-device). `cobalt.log` should be used as a replacement to `console.log` in your habits. Default is false.

_**events**_ : A key/value javascript object to set a first set of handlers to catch events from the native side. See the [receiving events](Receiving-events) page for more details.

Example :

    cobalt.init({
        debug : true,        
        events : {
           "hello" : function(data,callback){
                cobalt.log('native said hello!');
           }
        }
    });

