

PB IOS subscribe et weblayers


# COTE WEB

```
cobalt.init();
```

-> génère aléatoirement un viewId qui sera envoyé au natif dans l'event cobaltIsReady

```
cobalt.subscribe('channel', listener)
cobalt.publish('channel', data)
```


# COTE IOS

A la réception d'un subscribe web, on enregistre cette webview uniquement aux events du channel.

Si par contre c'est le natif qui fait un subscribe, par défaut on ne subscribe QUE la vue principale : 

```
cobalt.subscribe('channel', listener)
```

=> enregistre ce listener uniquement sur la webview principale.

Pour subscribe les deux webview, il faut faire un :

```
cobalt.subscribe('channel', listener)
cobalt.subscribeWeblayer('channel', listener)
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

-> permetre de définir un id pour cette webview.

## Côté natif

avoir en + (ou à la place de subscribeWeblayer)

```
cobalt.subscribe('channel', "webId", listener)
```

-> permet d'enregister un listener natif uniquement sur ce webId.

