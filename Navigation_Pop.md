This function is part of the [navigate functions](Navigation) to switch between views in a Cobalt application.

![](pictures/pop.png)

### Pop

With _**cobalt.navigate.pop()**_, the current view is closed and Cobalt comes back to the latest page in the current navigation. On iOS, there is a slide back transition and on Android, the activity is closed.

**pop** takes an optionnal parameter :

* _**data**_ (optionnal) data to send back to the previous page. The previous page will receive this data in the [onPageShown event](Cobalt-Web-Lifecycle-Events#OnPageShown).


### popTo

_**cobalt.navigate.popTo(options)**_, can take the same options than the push command. In this case, Cobalt will try to pop to the last occurrence of a view using this combinaison in the navigation history.

**options** may contains the folowing :

* _**page**_ (required) is the html page you want to load from the root web folder. This parameter is required for the "push" and "modal" types.

* _**controller**_ (optionnal) is the name of the view you want to load. This view should be defined in the [cobalt.conf](cobalt.conf) file. Default to a Cobalt controller.

* _**data**_ (optionnal) data to send back to the previous page. The previous page will receive this data in the [onPageShown event](Cobalt-Web-Lifecycle-Events#OnPageShown).
 


### Examples

    //pop the current page
    cobalt.navigate.pop();

    //pop to the previous index page
    cobalt.navigate.popTo({ page : "index.html", controller:"myController" });