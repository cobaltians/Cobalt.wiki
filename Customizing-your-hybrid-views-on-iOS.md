If there is no xib matching the class name defined in [cobalt.json](cobalt.json), Cobalt uses the default CobaltViewController.xib which is a custom view containing a webview that fits the entire view.

If you want to use a different size webview and mix it with some native components, you have to create a xib file with the same name as your viewcontroller.

Finally, the UIWebView added to the xib must be binded to "webview" IBOutlet.

Since 0.2.6, the webview is embedded (as its headerView) in a UITableView in order to use native pull to refresh. The UITableView has to be binded to "view" IBOutlet.

If you look for samples, you can take a look at CobaltViewController.xib or custom xibs in CatalogApp.