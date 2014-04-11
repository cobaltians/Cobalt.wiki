### How to set up your web app with cobalt

First, create a **www** folder into a native project. See each OS tutorial to do that :

* [Android Setup](wiki/Android-Setup)
* [iOS Setup](wiki/iOS-Setup)

### Add the cobalt.conf file

The [cobalt.conf](navigation#the-cobaltconf-file) file is used to set up the native controller you will use for each cobalt view.

The minimal cobalt.conf file should be like this :

    {
        "default":{
            "iosClassName":"CobaltViewController",
            "androidClassName":"com.example.hello.activities.MainActivity"
        }
    }

The Android classes names must be adapted to your current project package name.

cobalt.conf must be in your www root.

### Add your web sources

This part is totally up to you. Organize it the way you want.

If you need some examples, check out the [cobalt/samples](https://github.com/cobaltians/cobalt/tree/0.3/samples) folder.

Keep in mind that each page is a html file and use localStorage to keep a context between them.

### Add and use cobalt.js

Your html pages will have to load the the cobalt.js file corresponding to your current OS.

* **Download the cobalt production files from [cobalt/distribution/web](https://github.com/cobaltians/cobalt/tree/0.3/distribution/web)**

Like PhoneGap there is no all-in-one-with-autodection version yet but we think about it :)

If you use cobalt for a real-world app and have no means to edit anything in cobalt, use the minified version.

### initialise cobalt.js in your web page

When the page is loaded, use cobalt.init() to initialize the communication between web and native.

You can pass options such as "debug", "events" or "debugInBrowser" to set some debugging or catching events.

See [cobalt.init](cobalt.init) for _cobalt.init_ documentation, or copy/paste the code in the next section.

### copy/paste startup page

Here is a copy/paste ready HTML page.

If you correctly installed the javascript files at the good place it should work. If you have trouble, refers to the HelloWorld or Catalog apps in the samples directory.

In this example we used Zepto, you can use your own lib. Cobalt is $()-dépendant only for some extreme debugging options.

    <!DOCTYPE html>
    <html>
        <head>
            <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
            <meta name="viewport" content="initial-scale=1.0, user-scalable=no, minimum-scale=1.0, maximum-scale=1.0"/>
            <link rel="stylesheet" href="css/style.css"/>
        </head>
        <body>
            <p>Hello Cobaltian !</p>
            <script type="text/javascript" src="js/zepto.js"></script>
            <script type="text/javascript" src="js/cobalt/cobalt.min.js"></script>
            
            <script>
                Zepto(function($){
                    
                    cobalt.init({
                        debug : true
                        events : {
                            "pullToRefresh" : function(data,callback){
                                cobalt.log('pullToRefresh received');
                                cobalt.sendCallback(callback);
                            }
                        }
                    });
                    cobalt.log('hello world !');
                });
            </script>
        </body>
    </html>