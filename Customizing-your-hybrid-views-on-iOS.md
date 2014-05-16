If there is no xib matching the class name defined in cobalt.conf, Cobalt use the default CobaltViewController.xib which is a custom view containing a webview that fits the entire view.

If you want to use webview of different size and mix it with native components, you have to create a xib file with same name as your viewcontroller.

Finally, the UIWebView added to the xib must be binded to "webview" IBOutlet.