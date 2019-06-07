This page is part of the Cobalt Publish/Subscribe pages. Don't miss the others.

* [Introduction to Cobalt PubSub messages](Introduction-to-Cobalt-PubSub-messages)
* [Publish/Subscribe on Android](Publish-Subscribe-on-Android)
* [Publish/Subscribe on iOS](Publish-Subscribe-on-the-iOS)

## Using Cobalt Publish/Subscribe

### cobalt.publish

Publish a JSON message to the specified channel.

**cobalt.publish( channel, message )**

* `channel` : (string) The name of the channel in which you want to send your message.
* `message` : (JSON object) The message that will be sent in the channel.

**Example :**

    cobalt.publish("myChannel",{
       myValue : 42,
       anotherValue : "foo"
    });


### cobalt.subscribe

Subscribe the current WebView to messages in the specified channel.

**cobalt.subscribe( channel, callback)**

* `channel` : (string) The name of the channel you want to subscribe.
* `callback` : (function) A javascript function to handle the messages when they'll come. This function receives one parameter : the message sent (JSON object).

**Example :**

    cobalt.subscribe("myChannel",function(message){
       cobalt.log('received something on myChannel', message);
    });

**Gotcha : **

* You can only set one listener for your webview. if you subscribe multiple time, only the latest listener will be called.

### cobalt.unsubscribe

Unsubscribe the current WebView to messages from the specified channel.

**cobalt.subscribe( channel )**

* `channel` : (string) The name of the channel you want to unsubscribe.

**Example :**

    cobalt.unsubscribe("myChannel");

## Special channels for web lifecycle 

There is a few special messages sent from cobalt to the web side to monitor page lifecycle.
* [Web Lifecycle messages](Cobalt-Web-Lifecycle-Messages)
