## What does a Cobalt project looks like ?

### An iOS project 

Here is what a typical Cobalt iOS project looks like.

<img style="float: left; width:210px;" src="pictures/ios_project_tree.png">

You can see Cobalt at the bottom and the www folder with web sources groups in blue.

You can organize your web code the way you want but we suggest you to create a common directory that will be shared with both OS apps.

And because there is a cobalt.js file for Android and another one for iOS, we suggest to have a platform directory to store files that may change between platforms.

If you are not an XCode expert, be aware that folders in the XCode project are not always linked to a real folder.

In this sample, we also added web files for plugins in the web folder. Native files for these plugins are in Frameworks.

Below is an other screenshot of the corresponding file tree.

<p style="clear:both;"></p>

<img style="" src="pictures/ios_files_tree.png">

### An Android project 

<img style="float: left; width:210px;" src="pictures/android_project_tree.png">

Here is what a typical Cobalt Android project looks like.

You can see native modules for Cobalt and the native side of the plugins. The web folder (names www in this sample) is a bit far away in the assets of the app sources.

Again, you can find the common folder and the platform one which contains cobalt.js files for Android.

This project tree correspond to the files tree as you can see below.

<img style="width:600px;" src="pictures/android_files_tree.png">

Then, organize your web sources the way you want. If you need some examples, check out the [Cobalt samples](Samples-list). Just keep in mind that each page is a html file and use localStorage to keep a context between them.

<p style="clear:both;"></p>

## Where to find cobalt.js files ?

Cobalt JavaScript files are concatened and minified into files for each platforms.

All your html pages will have to load them to be able to use Cobalt capabilities. Here they are :

* [Cobalt-Web-Android](https://github.com/cobaltians/cobalt/Cobalt-Web-Android)
* [Cobalt-Web-iOS](https://github.com/cobaltians/cobalt/Cobalt-Web-Android)

If you use cobalt for a real-world app and have no means to edit anything in cobalt, **use the minified version**.


## What do I do with them ?

Now, you will have to initialize Cobalt when the page is loaded.

For this purpose, include cobalt.min.js in the head of your document and call [cobalt.init](cobalt.init)() once the page is ready.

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
            <script type="text/javascript" src="js/cobalt/cobalt.min.js"></script>
            
            <script>
                document.addEventListener("DOMContentLoaded", function() {
                    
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


In this example, we used DOMContentLoaded to know when DOM is loaded. You can use your own lib and your favorite "onReady" event (Samples are using the Zepto library).

## And now ?

Now you are ready to use Cobalt in your app. 

Check out the features and navigation guides at this wiki's [home page](Home) and enjoy the Cobalt power :)
