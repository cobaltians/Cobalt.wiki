cobalt.init is the only mandatory function you will need to call to create a cobalt app.

It should be executed as soon as the dom is ready. Not all cobalt functions called before the cobalt.init will work.

See the [web setup](Web-Setup) page for where to call it.

### _**cobalt.init(options)**_

**options** is an optional key/value javascript object where every key is optional. That's why it is called "options". great.


Here is what you can add into **options** :

- _**debug**_ : Boolean used to disable logs for production. See [Debugging section](Debugging) for more. Default is true.

