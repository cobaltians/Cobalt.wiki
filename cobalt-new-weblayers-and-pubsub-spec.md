
# COTE WEB

```
cobalt.init();
```

-> génère aléatoirement un viewId qui sera envoyé au natif dans l'event cobaltIsReady. cet id servira au natif en principe.

## cobalt.publish

Publish a give message in the specified channel.

**cobalt.publish( channel, message )**

* `channel` : (string) The name of the chanel in which you want to send your message.
* `message` : (JSON object) The message that will be sent in the channel.

**Example :**

    cobalt.publish("myMessages",{
       myValue : 42,
       anotherValue : "foo"
    });

If the channel does not exist, it does nothing.

## cobalt.subscribe

Subscribe the current WebView to messages from the specified channel.

**cobalt.subscribe( channel, callback)**

* `channel` : (string) The name of the chanel you want to subscribe.
* `callback` : (function) A javascript function to handle the messages when they'll come. This function receives one parametter : the message sent (JSON object).

**Example :**

    cobalt.subscribe("myMessages",function(message){
       cobalt.log('received something on myMessages', message);
    });

If the channel does not exist, it creates it.

## cobalt.unsubscribe

Unsubscribe the current WebView to messages from the specified channel.

**cobalt.subscribe( channel)**

* `channel` : (string) The name of the chanel you want to unsubscribe.

**Example :**

    cobalt.unsubscribe("myMessages");

If the channel does not exist, it does nothing.

# COTE IOS

A la réception d'un subscribe web, on enregistre cette webview uniquement aux events du channel.

Si par contre c'est le natif qui fait un subscribe : 

```
[Cobalt subscribeToChannel @"channel" withBlock ^(NSDictionary * data) {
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
