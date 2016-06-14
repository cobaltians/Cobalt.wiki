This function is part of the [navigate functions](Navigation) to switch between views in a Cobalt application.

![](pictures/pop.png)

### Pop

With _**cobalt.navigate.pop(options)**_, the current view is closed and Cobalt comes back to the latest page in the current navigation. On iOS, there is a slide back transition and on Android, the activity is closed.

**options** is an optionnal object parameter that may contains the folowing keys:

* _**data**_ (optionnal) data to send back to the previous page. The previous page will receive this data in the [onPageShown event](Cobalt-Web-Lifecycle-Events#OnPageShown).

* _**page**_ (optionnal) is the html page on which you want to go back. Cobalt will go backward and stop on the first matching couple of `page` and `controller` it found.

* _**controller**_ (optionnal) is the name of the view on which you want to go back. This view should be defined in the [cobalt.conf](cobalt.conf) file. Default to any Cobalt controller.



### Examples

    //pop the previous page
    cobalt.navigate.pop();

    //pop the previous page with some data
    // previous page will receive {foo: 'bar'} in onPageShown data.
    cobalt.navigate.pop({ data: { foo: 'bar'}}); 
    
    //pop to the previous index page with controller myController
    cobalt.navigate.popTo({ page : "index.html", controller:"myController" });