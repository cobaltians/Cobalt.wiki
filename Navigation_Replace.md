This function is part of the [navigate functions](Navigation) to switch between views in a Cobalt application.

### Replace

![](pictures/replace.png)

_**cobalt.navigate.replace(options)**_ will replace the current page with the page you want without changing the app history. 

The whole Activity or controller is replaced, it means the current page won't be in the navigation stack and you will not be able to pop to it.

You can use this for examples for a multiple steps form, an ad, or a side-menu implementation.

**options** may contains the folowing :

* _**page**_ (required) is the html page you want to load from the root web folder. This parameter is required for the "push" and "modal" types.

* _**controller**_ is the name of the view you want to load. This view should be defined in the [cobalt.conf](cobalt.conf) file. Default to a Cobalt controller.

* _**data**_ Optionnal data to send to the next page. The next page will receive this data in the [onPageShown event](Cobalt-Web-Lifecycle-Events#OnPageShown).

* _**animated**_ : Define if the page transition should be animated or not. Default to true.

* _**clearHistory**_ : use this boolean to clear the whole navigation hystory while replacing the current view. This sets the next page as the root page of your app. You may use this for a signIn or signOut experience. Default is false.

![](pictures/replaceClearHistory.png)

### Examples

    //replace the current page with next.html and a default controller
    cobalt.navigate.replace({ page : "next.html" });

    //replace the current page with next.html and a MyCustomControllerName controller with no animation.
    cobalt.navigate.replace({ page : "next.html", controller:"myController", animated:false });
    
    //load home.html and sets it as the new root page of your app
    cobalt.navigate.replace({ page : "home.html", clearHistory : true });