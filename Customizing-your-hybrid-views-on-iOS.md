If there is no xib matching the class name defined in cobalt.conf, Cobalt uses the default CobaltViewController.xib which is a custom view containing a webview that fits the entire view.

If you want to use a different size webview and mix it with some native components, you have to create a xib file with the same name as your viewcontroller.

Finally, the UIWebView added to the xib must be binded to "webview" IBOutlet.