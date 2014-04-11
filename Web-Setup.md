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

### Add your web sources and use cobalt.js 

Organize your sources the way you want. If you need some examples, check out the [cobalt/samples](https://github.com/cobaltians/cobalt/tree/0.3/samples) folder. Just keep in mind that each page is a html file and use localStorage to keep a context between them.

All your html pages will have to load the the cobalt.js file corresponding to your current OS.

* **Download the cobalt production files from [cobalt/distribution/web](https://github.com/cobaltians/cobalt/tree/0.3/distribution/web)**

If you use cobalt for a real-world app and have no means to edit anything in cobalt, use the minified version.

### initialise cobalt.js in your web page

When the page is loaded, use [cobalt.init](cobalt.init)() to initialize the communication between web and native.

See [cobalt.init](cobalt.init) for documentation, or copy/paste the code below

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
                        //debugInBrowser : true
                        events : {
                            //add your own handlers here, if any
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


If you correctly installed the javascript files at the good place it should work. If you have troubles, refers to the HelloWorld or Catalog apps in the samples directory. Or take a look again at the [cobalt.init](cobalt.init) page.

In this example we used Zepto.js to know when DOM is loaded, you can use your own lib. Cobalt is only $()-dépendant for some extreme debugging options you probably won't need (debugInLogDiv).