Cobalt PubSub system allows you to exchange messages between web views or between web and native following the [Publish/Subscribe pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern).

You can send messages to channels and subscribe to them whenever you are on native or web side. 


# Web side

## cobalt.publish

Publish a given message in the specified channel.

**cobalt.publish(channel, message)**

* `channel`: (string, mandatory) The name of the channel in which you want to send your message.
* `message`: (JSON object, optional) The message that will be sent to the channel.

**Example:**

    cobalt.publish("myMessages",{
       myValue : 42,
       anotherValue : "foo"
    });

If the channel has not been subscribed yet or has no subscribers anymore, it does nothing.

## cobalt.subscribe

Subscribes the callback for the current WebView to messages from the specified channel.

**cobalt.subscribe(channel, callback)**

* `channel`: (string) The name of the channel you want to subscribe.
* `callback`: (function) A javascript function to handle the messages when they'll come. This function receives one parameter: the message sent (JSON object).

**Example:**

    cobalt.subscribe("myMessages",function(message){
       cobalt.log('received something on myMessages', message);
    });

_Note: you cannot register several callbacks for a WebView on the same channel, only the latest callback subscribed will be called_

## cobalt.unsubscribe

Unsubscribe every callback registered for the current WebView to messages from the specified channel.

**cobalt.unsubscribe(channel)**

* `channel`: (string) the name of the channel you want to unsubscribe.

**Example:**

    cobalt.unsubscribe("myMessages");

**/!\ Do not forget to unsubscribe when not needed anymore**

Native will automatically remove your subscription if your WebView holder has been destroyed, but it's cleaner to do it manually ;)

# iOS side

## Cobalt publish

```
[Cobalt publish:(NSDictionary *) message
      onChannel:(NSString *) channel]
```


* `message`: the message that will be sent in the channel.
* `channel`: the name of the channel in which you want to send your message.

**Example:**

```
[Cobalt publish:@{@"hello": @"world"}
      toChannel:@"channel"];
```

## Cobalt subscribe

```
[Cobalt subscribe:(id) object
        toChannel:(NSString *) channel
        withBlock:(void (^)(NSDictionary *)) block]
```

* `object`: the object which subscribes to the channel.
* `channel`: the name of the channel the object subscribes to.
* `block `: a block to handle the messages when they are published. The block takes one parameter, `data`, a `NSDictionary`, which contains the message sent.

**Example:**

```
[Cobalt subscribe:self
        toChannel:@"channel"
        withBlock:^(NSDictionary *message) {
            NSLog(@"Received message %@", message)
        }];
```

## Cobalt unsubscribe

```
[Cobalt unsubscribe:(id) object
        fromChannel:(NSString *) channel]
```

* `object`: the object which were subscribed to the channel.
* `channel`: the name of the channel the object were subscribed to.

**Example:**

```
[Cobalt unsubscribe:self
        fromChannel:@"channel"];
```

# Android side

## Cobalt publish

**Cobalt.publish(JSONObject message, String channel)**

* `message`: the message that will be sent in the channel.
* `channel`: the name of the channel in which you want to send your message.

**Example:**

```
JSONObject message = new JSONObject();
message.put("hello", "world");
Cobalt.publish(message, @"channel");
```

## Cobalt subscribe

**Cobalt.subscribe(Object object, String channel, PubSubListener listener)**

* `object`: the object which subscribes to the channel.
* `channel`: the name of the channel the object subscribes to.
* `listener `: a listener to handle the messages when they are published. `PubSubListener` is an interface which declares a single method `public void onMessage(JSONObject data)` fired when a message is fired.

**Example:**

```
Cobalt.subscribe(this, "channel", new PubSubListener() {

    @Override
    public void onMessage(JSONObject data)
    {
        Log.d("Cobalt", "Received message " + data);
    }
});
```

## Cobalt unsubscribe

**Cobalt.unsubscribe(Object object, String channel)**

* `object`: the object which were subscribed to the channel.
* `channel`: the name of the channel the object were subscribed to.

**Example:**

```
Cobalt.unsubscribe(this, "channel");
```

# Dark side (of the moon)

Nothing here, just a joke :P

# Under the hood

```
cobalt.init();
```

-> génère aléatoirement un viewId qui sera envoyé au natif dans l'event cobaltIsReady. cet id servira au natif en principe.