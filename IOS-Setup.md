## create a new IOS project

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/newProject_ios.png?raw=true)  

## Adding Cobalt 

### Using source files

Once your project is created, import the Cobalt framework in your workspace too by cloning it from Github.

Drag and drop the **cobalt/sources/iOS/Cobalt** folder in your new project Frameworks folder.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/import_Cobalt_IOS.png?raw=true)

Do not tick the "copy items[...]" option if you are using an under-development version of Cobalt and want your Cobalt code within your Xcode project to be updated as you update Cobalt.

### As library

Once your project is created, get the last release, then import the `distribution/iOS/Cobalt` folder into your workspace frameworks.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/import-cobalt-as-library.png?raw=true)

That's it.

## Adding a www folder

This folder contains the web part of the application : web pages, styles, javascript libraries. As it is an essential part of the application, we let you define your own folders hierarchy.

Let's start by creating a www folder in your app directory and add it to the project by drag & drop.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/import_www_IOS.png?raw=true)

Notice that we have ticked folder reference to keep files organisation within the bundle file. Do not tick "copy items[...]" option if you want the content to be automatically updated. The created group will appear in blue in Xcode Project Navigator

## Initialise the web side

Once the www folder is linked to the projet, it is time to make it yours and initialise cobalt on the web side.

Jump to the [Web Setup](Web-Setup) page to do this. Don't forget to come back ;)

## Load your first html page

### Create a Cobalt Controller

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

### Load the page you want in the didFinishLaunchingWithOptions method

Finally, you have to declare your web folder location and load your ViewController from the AppDelegate:

```
#import "Cobalt.h"
#import "CobaltViewController.h"

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Override point for customization after application launch.
    [Cobalt setResourcePath:myResourcePath];    // default: [NSString stringWithFormat:@"%@%@", [[NSBundle mainBundle] resourcePath], @"/www/"]
    UIViewController * viewController = [CobaltViewController getViewControllerForController:@"default" andPage:@"index.html"];
    UINavigationController * navigationController = [[UINavigationController alloc] initWithRootViewController:viewController];
    self.window.rootViewController = navigationController;
    
    [self.window makeKeyAndVisible];
    return YES;
}
```

By default index.html should be loaded if you don't specify any page.

## Enable debug

Add the following in your project prefix file in order to activate Cobalt logs

```
#define DEBUG_COBALT    1
```