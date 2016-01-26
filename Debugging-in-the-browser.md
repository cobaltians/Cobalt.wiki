When you create an hybrid app, you probably won't test every line of code on a real device.

Here is how to build a cobalt app in the browser and test your code.

### Enable debugInBrowser

The [cobalt.init](cobalt.init) function has a boolean to simplify most of the debugging job.

If you launch your page without it, cobalt.js will think it is used in the device's browser. And try to call some inexisting Android class or do some redirect if you use the ios script.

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

Cobalt events are added to the cobalt.events object. Open your console and try :

     cobalt.events.sayHello({ some : "values" })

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

Or, easier, you can call the latest defined callback like this :

    cobalt.callbacks.latest({ result : 42 });


### Navigation

Navigation is disabled in debugInBrowser mode. But if you press the 'ctrl' key of your keyboard while doing a cobalt.navigate command, we try to open or close the page in your browser. Give it a try, you may need to disable popup blocking to make it work.

### Alerts

Alerts are shown in a rought window.prompt. This will help you check if your callbacks are ok.

Here is what it looks like in Chrome :

![Image](pictures/alerts_debug.png?raw=true)  

Reply with your choice index.


### Some things won't work


* Toasts will just be logged instead. 

* pullToRefresh and infiniteScroll will have to be triggered by hand with cobalt.userEvents.pullToRefresh('foo','bar')

### For hard times, there is more

There is also a **debugInDiv** boolean to track down more things. Read more about it in [cobalt.init](cobalt.init).