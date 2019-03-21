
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
[Cobalt subscribeToChannel @"channel" withBlock ^ void (JSON dict) {
    Cobalt.log(@"Recevied dict", dict)
}]
```


# COTE Android

```
Int subscribeReference = Cobalt.Subscribe("channel", new Cobalt.PubSubReceiver() {
    @Override
    public void onMessage(JSONObject data) {
        Log.d("Received message", data)
    }
};
```

```
Cobalt.unsubscribe(subscribeReference);
Cobalt.unsubscribe(channel, receiver);
```


# Autre questions

- Sous Android et iOS, serait-il possible d'imaginer des `cobalt.subscribe` qu'on pourrait appeler de n'importe quelle classe ?
