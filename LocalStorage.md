[LocalStorage](http://dev.w3.org/html5/webstorage/) is a persistent storage available from JavaScript. It is specific to a website but shared across all tabs you may have opened on this site.

In a Cobalt application, you may need to manipulate data across the different pages you show. For this purpose, LocalStorage is the easiest way to go.

## Android bug fixed

On every platform, except Android, LocalStorage is shared across the WebViews. 
On Android it was a bit messy. An item created from the WebView A was available from the WebView B. But when it was updated from the WebView B, it wasn't on the WebView A.

So we have fixed this by using an Android database and redirecting all requests to LocalStorage to the native one.
We have implemented `setItem`, `getItem`, `removeItem`, and `clear` from the W3C specification and override the window.localStorage with ours.

## Cobalt LocalStorage helper

LocalStorage is a string-only storage by default. 
We have created a LocalStorage helper in Cobalt to help you **store JSON objects, dates, numbers in LocalStorage**.

### _**cobalt.storage.setItem(name, value, type)**_

Works exactly the same as the W3C's one but accepts an optional third parameter.

* _**name**_: the key of the item you want to store (string)

* _**value**_: its new value. If the type is not set, this will be roughly converted to a string by JavaScript

* _**type**_ (optional): the type of the value you want to store. If the type is unknown, a conversion will be made to store it as a string, and ensure the getItem will give you back the same object.

Known types are `json` `int`, `float`, `date`. Others are handled by javascript.

### _**cobalt.storage.getItem(name, type)**_

Works exactly the same as the W3C's one but accepts an optional second parameter.

* _**name**_: the key of the item you want to retrieve (string)

* _**type**_ (optional): The type of the the value you want to retrieve. This type should match the one you have used when setting the item.

### _**cobalt.storage.removeItem(name)**_

Works exactly the same as the W3C's one.

### _**cobalt.storage.clear()**_

Works exactly the same as the W3C's one.

### examples

	cobalt.storage.setItem('town','Lannion');
	cobalt.storage.getItem('town');
	//returns 'Lannion'

	cobalt.storage.setItem('age',42);
	cobalt.storage.getItem('age');
	//returns '42' (string)
	cobalt.storage.getItem('age','int'); //there is also float, date, json
	//returns 42 (number)

	cobalt.storage.setItem('user',{name:'foo',age:60},'json');
	cobalt.storage.getItem('user','json');
	//returns {name:'foo',age:60} (object)

## What about sessionStorage ?

Well, it's not available right now. It **may** work for iOS, Tizen and Blackberry 10 but we have not tested. Meanwhile, be sure to delete all the keys you have used or make a `clear` at application start-up.

We will probably implement this once the page events feature is added to the core.
