When you create an hybrid app, you probably won't test every line of code on a real device.

Here is how to build a cobalt app in the browser and test your code.

### Open files in your browser or use a small local webserver

Cobalt pages can be loaded in directly in the browser except if they contain some ajax calls because of crossdomain issues.
If your app uses Ajax, use a small server like wamp/mamp or event apache to serve your local files.

### Test an event handler

Let say you have set a nice event handler in your web page and you want to test it.

    cobalt.init({
        debug : true,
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

Navigation is disabled in the browser. You have to open the file in another browser tab to mimic the page push.
But if you press the 'ctrl' key of your keyboard while doing a cobalt.navigate command, we try to open or close the page in your browser. Give it a try, you may need to disable popup blocking to make it work.

### Alerts

Alerts are shown in a rought window.prompt. This will help you check if your callbacks are ok.

Here is what it looks like in Chrome :

![Image](pictures/alerts_debug.png?raw=true)  

Reply with your choice index.


### Some things won't work


* Toasts will just be logged instead. 

* pullToRefresh and infiniteScroll will have to be triggered by hand with cobalt.userEvents.pullToRefresh('foo','bar')

### For hard times, there is more

There is a **debugInDiv** boolean to track down more things. It logs everything into a div appended to the body. we hope you won't need this.