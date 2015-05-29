On Android, a back button allows you to go to the previous page.

Sometimes, you will need to :

* **disable this back button**, 
* ask the user before quitting an app,
* allow usage on a condition.

We provide an event and a callback system to handle this.

## onBackButtonPressed

To know when the back button is pressed (or when the blackberry10 swipe back gesture is done), you will have to catch the onBackButtonPressed event.

	cobalt.init({
	    debug : true,
	    events:{
	        "onBackButtonPressed":function(data, callback){
	            cobalt.log('you pressed back button');
	            cobalt.sendCallback(callback,{value : true});
	        }
	    }
	});


Notice the callback call. **To allow or disable the native back button action, you will have to reply true or false to the native side.**

If you don't catch the "onBackButtonPressed" event, Cobalt catches it for you and allows the back action.

### Ask before quit example

In the Catalog sample app, on index.html page, we ask the user to confirm before quitting the app. Here is the code :

	cobalt.init({
	    debug : true,
	    events:{
	        "onBackButtonPressed":function(data, callback){
                cobalt.alert({
                    title : 'Quit ?',
                    message : "Are you sure you want to quit the app ?",
                    buttons : ["Yes","No"],
                    callback:function(data){
                        if (data.index===0){
                            //allow quitting
                            cobalt.sendCallback(callback,{value : true});
                        }
                    }
                });
            }
	    }
	});



