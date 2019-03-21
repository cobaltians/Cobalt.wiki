
# Migrating From 0.6 to 1.0

We removed cobalt events. Now, we use a publish/subscribe pattern for all exchanges between web and native.

Bye bye events, callbacks, onUnhandledEvent etc.


## On web side 

### Sending event and handling callbacks


#### Sending simple event 

Before

    cobalt.sendEvent('eventName', { hip:1, hop:2 })

After

    cobalt.publish('channelName', { hip:1, hop:2 })

*warning : all subscribers will receive it.*

#### Sending event with callback

Before

    cobalt.sendEvent('eventName', { hip:1, hop:2 }, function(result){
      console.log('result is', result)
    })

After

    cobalt.subscribe('myResultChannel#42', function(result){
      console.log('result is', result)
    });
    cobalt.publish('channelName', { hip:1, hop:2, replyTo:'myResultChannel#42' })

*warning : if you don't want side effects, be sure that replyTo channel name is unique.*

### Receiving events

#### Receiving simple event 

Before

    cobalt.addEventListener('eventName', function(data){
     console.log('data is', data)
    })


After

    cobalt.subscribe('channelName', function(data){
      console.log('data is', data)
    })

*warning : you will receive all messages sent to this channel.*

#### Receiving event with callback

Before

    cobalt.addEventListener('eventName', function(data, callback){
      console.log('data is', data)
	  cobalt.sendCallback(callback, { result: 42 })
    })


After

    cobalt.subscribe('channelName', function(data){
      console.log('data is', data)
      cobalt.publish(data.replyTo, { result: 42 })
    })
    
*warning : native side will have to give a replyTo channel name.*

#### Receiving simple events in cobalt.init

Before

    cobalt.init({
        events: {
           "eventName": function(data, callback) {
               console.log('data is', data)
           }
        }
    })


After

    cobalt.init();
    cobalt.subscribe('channelName', function(data){
      console.log('data is', data)
    })

#### Receiving events with callback in cobalt.init

Before

    cobalt.init({
        events: {
           "eventName": function(data, callback) {
               console.log('data is', data)
               cobalt.sendCallback(callback, { result : 42})
           }
        }
    })


After

    cobalt.init();
    cobalt.subscribe('channelName', function(data){
      console.log('data is', data)
      cobalt.publish(data.replyTo, { result: 42 })
    })
    
*warning : native side will have to give a replyTo channel name.*

### Receiving page lifecycle events

All [lifecycle events](Cobalt-Web-Lifecycle-Events) are now virtually sent to `lifecycle:eventName` channels

Before

    cobalt.init({
        events: {
           "onPageShown": function(data) {
               console.log('page is shown')
           },
           "onAppStarted": function(data) {
               console.log('app just started')
           },
           "onAppBackground": function(data) {
               console.log('app is moved to background')
           }
           "onAppForeground": function(data) {
               console.log('page is back at front')
           }
        }
    })
    // or 
    cobalt.addEventListener("onBackButtonPressed", function(data, callback){
        cobalt.log('you pressed back button');
        cobalt.sendCallback(callback,{value : true});
    });

After

    cobalt.init();
    cobalt.subscribe('lifecycle:onPageShown', function (data){
        console.log('page is shown')
    });
    cobalt.subscribe('lifecycle:onAppStarted', function (data){
        console.log('app just started')
    });
    cobalt.subscribe('lifecycle:onAppBackground', function (data){
        console.log('app is moved to background')
    });
    cobalt.subscribe('lifecycle:onAppForeground', function (data){
        console.log('page is back at front')
    });
    cobalt.subscribe('lifecycle:onBackButtonPressed', function (data){
        cobalt.log('you pressed back button');
        cobalt.publish(data.callback, {value : true});
    });

*Note that these events are just received for your page. This means for example that you can't listen to every "onPageShown" of the app.*