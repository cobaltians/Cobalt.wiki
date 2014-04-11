cobalt.init is the only mandatory function you will need to call to create a cobalt app.

It should be executed as soon as the dom is ready. Every cobalt function called before the cobalt.init won't work.

See the [web setup](Web-Setup) page for where to call it.

### _**cobalt.init(options)**_

**options** is an optional key/value javascript object where every key is optionnal. That's why it is called "options". great.

Here is what you can add into **options** :

_**debug**_ : Boolean that allows [cobalt.log](log) to send logs to the native console. cobalt.log should be used as a replacement to console.log in your habits. Default is false.

_**events**_ : A key/value javascript object to set a first set of handlers to catch events from the native side. See the [receiving events](Receiving-events) page for more details.

_**debugInBrowser**_ : Boolean to disable native calls and log everything in the web console instead. Use this to debug your app in the browser and don't forget it when you deploy on a device ;). Default is false. More about [browser debuging](Debuging-in-the-browser)

_**debugInLogDiv**_ : Boolean to add a cobalt log div at the end of the body. This div will contains every exchanges between the web and the native. It can be usefull in very extreme debugging cases. We hope you won't need this often.

Example :

    cobalt.init({
        debug : true,
        //debugInBrowser : true,
        events : {
           "hello" : function(data,callback){
                cobalt.log('native said hello!');
           }
        }
    });

