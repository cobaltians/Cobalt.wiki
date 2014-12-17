When you create an hybrid app, you probably won't test every line of code on a real device.

Here is how to build a cobalt app in the browser and test your code.

### Enable debugInBrowser

The [cobalt.init](cobalt.init) function has a boolean to simplify most of the debugging job.

If you launch you page without it, cobalt.js will think it is used in the device's browser. And try to call some inexisting Android class or do some redirect if you use the ios script.

Add this magic in cobalt.init :

    cobalt.init({
        debug : true,
        debugInBrowser : true,
    });

Everything you send to the native side will now be logged in the javascript console.

**Don't forget to set back this boolean to false when testing on the device!** I have written this in bold but I'm sure you will ;)

### Test an event handler

Let say you have set a nice event handler in your web page and you want to test it.

    cobalt.init({
        debug : true,
        debugInBrowser : true,
        events : {
            "sayHello" : function( data, callback ){
                cobalt.log('native is saying hello and sent data=', data)
            }
        }
    });

Cobalt events are added to the cobalt.userEvents object. Open your console and try :

     cobalt.userEvents.sayHello({ some : "values" })

Here it is :)

### Test a callback

If you sent an event to the native side and defined a callback like this :

    cobalt.sendEvent('doSomething',{ some : "data"}, function(data){
        cobalt.log('task is finished and data is', data);
    });

This print you something like this in the javascript console :

    sending {"type":"event","event":"doSomething","data":{ "some" : "data"}, callback : 2}

Then, you can test you callback with something like this in the javascript console :

    cobalt.callbacks[2]({ result : 42});


### Some things won't work

* All the navigation is disabled in debugInBrowser mode. Maybe we will add a href change to allow faster debugging. In the meantime that, you will have to open the html page yourself when you call cobalt.navigate("push","foo.html") or cobalt.webLayer("show","bar.html").

* Toasts will be logged instead. 
* Alerts won't be shown at all but you will see options sent in the console.

* pullToRefresh and infiniteScroll will have to be triggered by hand with cobalt.userEvents.pullToRefresh('foo','bar')

More debug boolean in [cobalt.init](cobalt.init).