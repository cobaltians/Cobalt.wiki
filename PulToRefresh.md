We think Pull-To-Refresh is now accepted as a common tool to refresh content. Sure, there has been fighting about whether pull-to-refresh should be accepted on Android or not. But it's over now, it's time to refresh, and accept it.

Cobalt provide an easy way to enable pull-to-refresh on your webviews. The gesture and the pull-to-refresh small header is done on the native side so it is smooth as you like, it is prepackaged and it can be customized.

## Enable Pull-to-Refresh in cobalt.conf

To enable the pull to refresh on a cobalt controller, use the boolean in cobalt.conf. 

Here is an example :

    {          
    	"default":{
    		"iosClassName":"CobaltViewController",
    		"androidClassName":"com.example.hello.activities.MainActivity",
    		"pullToRefresh":true
    	}
    }

For more details on cobalt.conf, read the (navigation) doc

