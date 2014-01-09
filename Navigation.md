Cobalt propose a navigation system based on native transitions. This allow fast and furious performances for your web apps :)

It allow the web side to push any web page and choose in which native controller the page will be shown. A default fullscreen controller is ready with cobalt but you can create your own, and start to mix web and native components on the same view.

## Using navigation on the web side

### _**cobalt.navigate(action, page, controller)**_

This functions allow you to do different kind of navigation actions. 

_**action**_ : you can choose between "push", "pop", "modale" and "dismiss" for the _action_ parameter.

_**page**_ is the html page you want to load from the root web folded. This parameter is required for the "push" and "modale" types.

_**controller**_ is the name of the view ou want to load. This view should be defined in the cobalt.conf file (see below). This parameter is useful for the "push" and "modale" types but not required.

#### push

With this action, cobalt will push the page you want. On Android, a new Activity is started. On iOS, the new view slide-in from the right of the screen.

#### pop

With this action, the current view is closed and cobalt comes back to the latest page in the current navigation. On iOS there is a slide back transition and on Android the activity is closed.

#### modale

With this
Permet d'afficher une nouvelle page HTML dans une "modale". Dans ce cas il faut définir navigationPageName et éventuellement navigationClassId. Sous ios fera une modale, changera simplement de vue sous Android.
"dismiss"

Permet de supprimer la modale courante et de revenir à la page précédent l'appel à nativeBridge.navigate("modale","..."). Fera un dismiss sur ios et un back custo sur android.

Attention, dépendance sur android : modale et dismiss ont besoin du script utils.storage.js pour fonctionner. 
Ajoutez utils.storage.js à votre page web, voici le lien svn :
https://pluton.haploid.fr/svn/haploid/svn/Externals/Javascript/utils/utils.storage.js
Toutefois l'option "storage: true" (voir plus haut) n'est pas obligatoire lors de la phase d'initialisation de la librairie.


navigationPageName est le nom du fichier html à charger. par exemple "user_list.html".

navigationClassId est un identifiant de la classe à afficher après la transition. Ce n'est pas forcément le nom de la classe lui-même, mais un identifiant indépendant de la plateforme. Celui-ci est à spécifier dans nativeBridge.conf. (voir la configuration de nativeBridge.conf)

Exemples d'utilisation :

nativeBridge.navigate("push","user_list.html")
nativeBridge.navigate("pop")
nativeBridge.navigate("push","user_list.html","WVWithInfiniteScroll")
nativeBridge.navigate("modale","user_options.html","XYController")
nativeBridge.navigate("dismiss")

Fonctionnement technique :
Un appel typique à navigate envoie un JSON comme celui-ci à la partie native :
{ "type":"typeNavigation", "navigationType":"push", "navigationPageName":"users.html","navigationClassId":"XYZController"}



### Push

TODO

### Pop

TODO

### Modale

TODO

### Dismiss

TODO

## The cobalt.conf file

TODO

## Under the hood

These are the messages sent to native side for each navigation type

    { "type":"navigation", "action":"push", data : { page :"index.html", controller: "myController" }
    { "type":"navigation", "action":"pop" }
    { "type":"navigation", "action":"modale", data : { page :"index.html", controller: "myController" }
    { "type":"navigation", "action":"dismiss" }
