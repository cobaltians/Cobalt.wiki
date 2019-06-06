Cobalt offers a navigation system based on native transitions. This allows fast and furious performances for your web apps :)

It allows the web content of your app to push any new web page and to choose in which native controller the page will be shown. A default fullscreen controller is packed with Cobalt but you can create your own, and start to mix web and native components on the same view.

## Using navigation on the web side

All navigation commands are in the cobalt.navigate scope :

* [cobalt.navigate.push](Navigation_Push), to push a new page
* [cobalt.navigate.pop](Navigation_Pop), to pop the current page
* [cobalt.navigate.popTo](Navigation_Pop#popTo), to pop to a specified previous page 
* [cobalt.navigate.modal](Navigation_Modals) and [cobalt.navigate.dismiss](Navigation_Modals), for an alternative navigation
* [cobalt.navigate.replace](Navigation_Replace), to replace the current page with another

## cobalt.json

All of theses commands rely on the existence of a cobalt.json file in the www folder, wich tells what native controller correspond to the named pages.

See [cobalt.json](cobalt.json) documentation

<!--
## Under the hood

These are the messages sent to the native side for each navigation type:

    { "type":"navigation", "action":"push", data : { page :"index.html", controller: "myController" }
    { "type":"navigation", "action":"pop" }
    { "type":"navigation", "action":"modal", data : { page :"index.html", controller: "myController" }
    { "type":"navigation", "action":"dismiss" }
    
-->