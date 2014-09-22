[localStorage](http://dev.w3.org/html5/webstorage/) is a persistent storage available from JavaScript. It is specific to a website but shared across all tabs you may have opened on this site.

In a Cobalt application, you may need to manipulate data across the different pages you shows. For this purpose, localStorage is the easier way to go.

## Android bug fixed

On every platforms except Android, localStorage is shared across the webviews. On Android it was a bit messy : An item created on webview A, was available on webview B. But when updated on webview B, it wasn't on webview A.

So we fixed this, by using an Android database and redirecting all access to localStorage to the native one.

We implemented `setItem`, `getItem`, `removeItem`, and `clear` from the W3C spec and override the window.localStorage with our new one.

## Cobalt localStorage helper

LocalStorage is a string-only storage by default. 

We created a localStorage helper in cobalt, to help you **store JSON objets, dates, numbers into localStorage**

### _**cobalt.storage.setItem(name, value, type)**_

Works exactly the same as the W3C's one but accept an optional third parameter.

* _**name**_ : the key of the item you want to store (string)

* _**value**_ : it's new value. If type is not set, this will be roughly converted to a string by JavaScript.

* _**type**_ (optionnal) The type of the the value you want to store. If the type is known, a conversion will be made to store it as a string, and ensure the getItem will give you back the same object.

known types are `json` `int`, `float`, `date`. All the rest is handled by javascript.

### _**cobalt.storage.getItem(name, type)**_

Works exactly the same as the W3C's one but accept an optional second parameter.

* _**name**_ : the key of the item you want to retrieve (string)

* _**type**_ (optionnal) The type of the the value you want to retrieve. This type should match the one you used when setting the item.

### _**cobalt.storage.removeItem(name)**_

Works exactly the same as the W3C's one

### _**cobalt.storage.clear()**_

Works exactly the same as the W3C's one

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

Well, it's now available right now. It **may** work for iOS, Tizen and Blackberry10 but we didn't test. In the meanwhile, be sure to delete all the keys you used or make a `clear` from time to time.

We will probably implement this once the pageEvents feature is added to the core.

