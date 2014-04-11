When you create an hybrid app, you probably won't test every line of code on a real device.

Here is how to build a cobalt app in the browser and test your code.

### enable debugInBrowser

The [cobalt.init](cobalt.init) function has a boolean to simplify most of the debugging job.

If you launch you page without it, cobalt.js will think it is used in the device's browser. And try to call some inexisting Android class or do some redirect if you use the ios script.

Add this magic in cobalt.init :

    cobalt.init({
        debug : true,
        debugInBrowser : true,
    });

Everything you send to the native side will now be logged in the javascript console.

** Don't forget to set back this boolean to false when testing on the device!** I written it bold but I'm sure you will ;)

