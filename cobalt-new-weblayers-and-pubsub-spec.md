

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

Si par contre c'est le natif qui fait un subscribe : 

```
myCobaltController.subscribe('channel', listener)
```

=> enregistre ce listener.

Dans tous les cas le listener reçoit en params

- data : `{ les données envoyée dans le publish }`
- extra : 

```
{
    webviewType : "main"/"weblayer" (de la vue qui reçoit)
}
```

# COTE Android

- On ajoute des methodes `this.subscribe` sur le fragment uniquement ?
- On ajoute des methodes `this.subscribe` sur l'activity aussi ?

# Autre questions

- Sous Android et iOS, serait-il possible d'imaginer des `cobalt.subscribe` qu'on pourrait appeler de n'importe quelle classe ?
