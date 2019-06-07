This function is part of the [navigate functions](Navigation) to switch between views in a Cobalt application.

### Modal

With _**cobalt.navigate.modal(options)**_ a new navigation is started from this point. You can choose a page and a controller, and push some other pages in it.

The new page appears from the bottom of the app to the top.

**options** may contains the folowing :

* _**page**_ (required) is the html page you want to load from the root web folder. This parameter is required for the "push" and "modal" types.

* _**controller**_ (optionnal) is the name of the view you want to load. This view should be defined in the [cobalt.json](cobalt.json) file. Default to a Cobalt controller.

* _**data**_ (optionnal) data to send to the next page. The next page will receive this data in the [cobalt:onPageShown message](Cobalt-Web-Lifecycle-Events#OnPageShown).

### Dismiss

When _**cobalt.navigate.dismiss()**_ is called in a page that has been opened with a _**cobalt.navigate.modal(options)**_, the user will be driven back to the page that opened the modal at first time.

dismiss takes an optionnal parameter :

* _**data**_ (optionnal) data to send back to the previous page. The previous page will receive this data in the [cobalt:onPageShown message](Cobalt-Web-Lifecycle-Events#OnPageShown).

### Examples

    //open next.html in MyCustomControllerName controller.
    cobalt.navigate.modal({ page : "next.html", controller:"myController" });
    
    //dismiss the current modal and navigation stack.
    cobalt.navigate.dismiss();


### Notice

This uses the real "modal" component on iOS but fakes it on Android.

We will rework the feature as soon we will be able to custom animations on push transistion and we will use the popTo command under the hood. 

We believe we will keep those modal and dismiss commands at least as a shortcut.