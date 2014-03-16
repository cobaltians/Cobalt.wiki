### create a new IOS project

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/newProject_ios.png?raw=true)  

### Add Cobalt as a project Library

Once your project is created, import the Cobalt framework in your workspace too by cloning it from github.

Drag and drop the **cobalt/sources/iOS** folder in your new project's Frameworks folder.

TODO : add image

You are now ready to use the Cobalt framework !

### Okay, I'm ready, what next ?

To fullfill your first app setup you will now need to do thoses things :

* adding a www folder
* initialise the web side
* load your first html page

###Adding a www folder

This folder contains the web part of the application : web pages, styles, javascript libraries. As it is an essential part of the application, we let you define your own folders hierarchy.

Let's start by adding the www folder in the project and add some files.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/create_group_added_folders_IOS.png?raw=true) 


###Initialise the web side

Once the www folder is linked to the projet, it is time to make it yours, and initialise cobalt on the web side.

Jump to the [Web Setup](wiki/Web-Setup) page to do this. Don't forget to come back ;)

###Load your first html page

#### Create a Cobalt Controller

In your controller header file, import "CobaltViewController.h" and make the ViewController inherit of it and implement CobaltDelegate protocol.

```
#import "CobaltViewController.h"

@interface ViewController : CobaltViewController<CobaltDelegate>

@end
```

Then you need to implement methods required by the CobaltDelegate protocol in the ViewController: 

```
#import "ViewController.h"

@implementation ViewController

- (BOOL)onUnhandledMessage:(NSDictionary *)message
{
    return NO;
}

- (BOOL)onUnhandledEvent:(NSString *)event withData:(NSDictionary *)data andCallback:(NSString *)callback
{
    return NO;
}

- (BOOL)onUnhandledCallback:(NSString *)callback withData:(NSDictionary *)data
{
    return NO;
}

@end
```

####Load the page you want in the didFinishLaunchingWithOptions method

Finally, you have to declare your web folder's location, and load your ViewController from the AppDelegate:

```
#import "Cobalt.h"
#import "CobaltViewController.h"

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Override point for customization after application launch.
    [Cobalt setResourcePath:myResourcePath];    // default: "/www/"
    UIViewController * viewController = [CobaltViewController getViewControllerForController:@"default" andPage:@"index.html"];
    UINavigationController * navigationController = [[UINavigationController alloc] initWithRootViewController:viewController];
    self.window.rootViewController = navigationController;
    
    [self.window makeKeyAndVisible];
    return YES;
}
```

By default index.html should be loaded if you don't specify any page.

#### Enable debug

TODO