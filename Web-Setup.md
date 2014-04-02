### How to set up your web app with cobalt

First, create a www folder into a native project. See each OS tutorial to do that.

* [Android Setup](wiki/Android-Setup)
* [iOS Setup](wiki/iOS-Setup)

### the cobalt.conf file

Then, add a cobalt.conf file. The minimal cobalt.conf file should be like this :

    {
        "default":{
            "iosClassName":"CobaltViewController",
            "androidClassName":"com.example.hello.activities.MainActivity",
            "pullToRefresh":true
        }
    }

The Android classes names should be adapted to your current project ones.

More on the cobalt.conf file [in this page](https://github.com/cobaltians/cobalt/wiki/navigation#the-cobaltconf-file).

### Add your web sources

Then, add your web source code. There is multiple way to organise your files.

In the helloWorld app (in [cobalt/samples](https://github.com/cobaltians/cobalt/tree/0.3/samples) folder), html files are at the www root, scripts are in js folder, css are in a css folder, etc

This part is totally up to you.

### link to cobalt.js or cobalt.min.js

You will then have to include the cobalt.js file corresponding to your current OS.
Like PhoneGap there is no all-in-one-with-autodection version yet but we think about it :)

If you use cobalt for a real-world app and have no means to edit anything in cobalt, use the minified version.

**Download the cobalt production files from [cobalt/distribution/web](https://github.com/cobaltians/cobalt/tree/0.3/distribution/web)**

### initialise cobalt.js in your web page

When the page is loaded, use cobalt.init() to initialize the communication between web and native.

You can pass options such as "debug", "events" or "debugInBrowser" to set some debugging or catching events.

See [here](cobalt.init) (TODO) for _cobalt.init_ documentation, or copy/paste the code in the next section.

### copy/paste startup page

Here is a copy/paste ready HTML page.

If you correctly installed the javascript files at the good place it should work. If you have trouble, refers to the HelloWorld or Catalog apps in the samples directory.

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
            <script type="text/javascript" src="js/cobalt/cobalt.js"></script>
            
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