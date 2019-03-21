

PB IOS subscribe et weblayers


# COTE WEB

```
cobalt.init();
```

-> génère aléatoirement un viewId qui sera envoyé au natif dans l'event cobaltIsReady. cet id servira au natif en principe.

```
cobalt.subscribe('channel', listener)
cobalt.publish('channel', data)
```


# COTE IOS

A la réception d'un subscribe web, on enregistre cette webview uniquement aux events du channel.

Si par contre c'est le natif qui fait un subscribe, par défaut on ne subscribe QUE la vue principale : 

```
myCobaltController.subscribe('channel', listener)
```

=> enregistre ce listener uniquement sur la webview principale.

Pour subscribe les deux webview, il faut faire un :

```
myCobaltController.subscribe('channel', listener)
myCobaltController.subscribeWeblayer('channel', listener)
````

Dans tous les cas le listener reçoit en params

- data : `{ les données envoyée dans le publish }`
- extra : 

```
{
    webviewType : "main"/"weblayer" (de la vue qui reçoit)
}
```

# Idée en rab mais sans doute inutile : 

## Coté web : 

```
cobalt.init({ viewId: 'maVuePrincipale' })
```

-> permet de définir un id pour cette webview.

## Côté natif

avoir en + (ou à la place de subscribeWeblayer)

```
myCobaltController.subscribe('channel', "webId", listener)
```

-> permet d'enregister un listener natif uniquement sur ce webId du controller courant.

# COTE Android

- On ajoute des methodes `this.subscribe` sur le fragment uniquement ?
- On ajoute des methodes `this.subscribe` sur l'activity aussi et on mimic iOS (subscribe et subscribeWeblayer) ?
- On ajoute pas de methode `this.subscribe` et on utilise `cobalt.subscribe` et on peut appeler ça de n'importe quelle classe ?


# Autre questions

sous iOS, serait-ce possible d'imaginer des Coablt.subscribe à la place de myCobaltController.subscribe ??
