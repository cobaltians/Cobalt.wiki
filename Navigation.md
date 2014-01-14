Cobalt propose a navigation system based on native transitions. This allow fast and furious performances for your web apps :)

It allow the web side to push any web page and choose in which native controller the page will be shown. A default fullscreen controller is ready with cobalt but you can create your own, and start to mix web and native components on the same view.

## Using navigation on the web side

### _**cobalt.navigate(action, page, controller)**_

This functions allow you to do different kind of navigation actions. 

* _**action**_ : you can choose between "push", "pop", "modale" and "dismiss" for the _action_ parameter.

* _**page**_ is the html page you want to load from the root web folded. This parameter is required for the "push" and "modale" types.

* _**controller**_ is the name of the view ou want to load. This view should be defined in the cobalt.conf file (see below). This parameter is useful for the "push" and "modale" types but not required.

### push

With this action, cobalt will push the page you want. On Android, a new Activity is started. On iOS, the new view slide-in from the right of the screen.

### pop

With this action, the current view is closed and cobalt comes back to the latest page in the current navigation. On iOS there is a slide back transition and on Android the activity is closed.

### modale

With this action, a new navigation is started from this point. you can choose a page and a controller and push some other pages in it. 

This uses the real "modale" component on iOS and fakes it on Android. 

### dismiss

When a _cobalt.navigate('dismiss')_ is called in a page that has been opened with a _cobalt.navigate('modale',...)_, the user will be driven back to the page that opened the modale on first time.

On iOS, the modale is closed. On Android, localStorage is used to store the latest controller and page options before the cobalt.navigate('modale',...)_. This controller is found back when the _cobalt.navigate('dismiss')_  is called or recreated.

An event "onWebLayerDismissed" is fired on the page that was below the webLayer when a webLayer is dismissed.
This event receive two args :
* **page** : the filename that was loaded into the webLayer. "myLayer.html" for example.
* **data** : the data object that was set when calling _cobalt.webLayer('dismiss',data)_ in the webLayer.

There is discussion on the bug tracker about if the modale/dismiss feature should be removed or not.

### Examples

Some navigate examples : 

    //push user_list.html in a default controller
    cobalt.navigate("push","user_list.html")
    //pop the current page
    cobalt.navigate("pop")
    //push user_list.html in MyCustomControllerName controller (should be defined in cobalt.conf)
    cobalt.navigate("push","user_list.html","MyCustomControllerName")
    //open user_options.html in a modal in the  XYZController controller (should be defined in cobalt.conf)
    cobalt.navigate("modale","user_options.html","XYZController")
    //close the current modale
    cobalt.navigate("dismiss")

## The cobalt.conf file

This file is required to specify the views of a cobalt application, if you don't want to use the default one everywhere.

This is a JSON file that contains one key per view. Each value define the view : its controller and options for the different platforms.

### Quick example

	{
	    "default":{
	    	"iosController" : "HybridViewController",
		"iosNib" : "HybridNib",
	        "androidController" : "fr.example.hybrid.activities.MainActivity"
	        "pullToRefresh" : true
	    },
	    "mYVideoController":{
	        "iosController":"HybridVideoViewController",
	        "androidController":"fr.haploid.hphybrid.activities.VideoActivity"
	    }
	}


### options detail

Each option is described below :

* _**iosController**_ (mandatory for iOS apps): The name of the class to use

* _**iosNib**_ (for iOs, optionnal): The name of the .xib file to use with the class name defined in _iosController'_. Default is the same name as the iosController

* _**androidController**_ (mandotory for Android apps): full package name of the controller class to use.

* _**pullToRefresh**_ (optionnal): If set to true, a pullToRefresh is added to the webview. Default is false. Read more about pull to refresh [here](pulToRefresh)

* _**infiniteScroll**_ (optionnal) : If set to true, a pullToRefresh is added to the webview. Default is false. Read more about infinite scroll [here](infiniteScroll)

### the default key

The default key allow you to specify the controller and options to use if a _cobalt.navigate('push/modale')_ is made without specifying a controller name, or when the specified controller is not found.



## Under the hood

These are the messages sent to native side for each navigation type

    { "type":"navigation", "action":"push", data : { page :"index.html", controller: "myController" }
    { "type":"navigation", "action":"pop" }
    { "type":"navigation", "action":"modale", data : { page :"index.html", controller: "myController" }
    { "type":"navigation", "action":"dismiss" }
