![](http://www.google.fr/imgres?imgurl=http%3A%2F%2Fwww.cobaltians.fr%2Fimages%2Fsingle-galaxy-s4.png&imgrefurl=http%3A%2F%2Fwww.cobaltians.fr%2F&h=1000&w=510&tbnid=368SAIKp6MumzM%3A&zoom=1&docid=yw38c9cbiUloLM&ei=_NB-Va3vEITV7AbG3YGgAg&tbm=isch&iact=rc&uact=3&dur=167&page=1&start=0&ndsp=36&ved=0CCcQrQMwAmoVChMIrd31guWRxgIVhCrbCh3GbgAk)

Pull-To-Refresh is now accepted as a common tool to refresh content since Apple and Google supports it natively. Sure, there has been fights about whether pull-to-refresh should be accepted on Android or not. But it's over now, it's time to refresh, and accept it.

Cobalt provides an easy way to enable pull-to-refresh on your webviews. The gesture and the pull-to-refresh small header is done on the native side so it is smooth as you like, it is prepackaged and it can be customized.

## Enable Pull-to-Refresh in cobalt.conf

To enable the pull-to-refresh on a cobalt controller, use the boolean in [cobalt.conf](cobalt.conf) .

Here is an example :

    {
        "controllers": {
            "default": {
                "ios":"ViewController",
                "android":".MyActivity",
                "pullToRefresh": true
            }
        }
    }

For more details on this file, see [cobalt.conf](cobalt.conf) and [navigation](navigation).

## Handle the event on the web side

Once you enable the pull-to-refresh in the config file, the webview will receive an event when the user pulls the webview.

You will have to :
* catch this event,
* refresh your content (call a webservice or anything),
* call the event callback to release.

If you don't do this last step, the pull-to-refresh control will stay deployed, in the "refreshing" state.

Here is how you do that, in javascript :

	cobalt.init({                    	
	    events:{
	        "pullToRefresh" : function(data, callback){
	            //event is catched! now, update your content !
                    myApp.update();
	            //then, release the control :
	            cobalt.sendCallback(callback);	            
	        }
	    }
	});

If your app calls a webservice to refresh its content, be sure to send the callback only once it's over. It will seem more natural for your users. They will see the loading message and be happy to have a feedback when it's done.

that's all ! If you are satisfied with the default pull-to-refresh we implemented, you can jump to the next functionality of your app.

Check the HelloWorld in the sample directory for a working example.

## Customize the Pull-To-Refresh header

On iOS, tint and text of the refresh control are customizable.

On Android, the four colors scheme of progress animation is customizable.

You can see example of this in the Cobalt Catalog app in the samples directory.
