# Installation


How to create a new IOS project ?

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/clone_img.png?raw=true)  

Clone the repository in your desktop. From cobaltians/cobalt repo, click the clone in Desktop button.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/newProject_ios.png?raw=true)  

Create a new Xcode project  ( let's start with a single view Application ).

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/create_group_added_folders_IOS.png?raw=true) 

Drag and drop the cobalt framework folder in your new project's Frameworks folder.
You are now ready to use Cobalt framework.



# HelloWorld

This section's goal is to teach you how to make a simple hello world project, feel free to download the source code from github (it is included in the .zip).

The app will consist in display a message each time you "pull-to-refresh" the view.

You first have to complete the steps described in the installation section.

##The web root folder

This folder contains the web part of the application, web pages, styles, javascript libraries. As it is an essential part of the application, we let you define your own folders hierarchy.

Let's start by adding the www folder in the project as our web root folder and some files in.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/tree_project_ios.png?raw=true) 

####nativeBridge.conf

This file is essential, it's the only configuration file you will need. In this case, this what it contains :

```
{          
    "default":{
                "iosClassName":"ViewController",
                "androidClassName":"com.example.hello.activities.MainActivity",
                				"pullToRefresh":true
            }
}
```
It means that the default view controller for IOS is ... ```ViewController.m``` ( for android it's ```MainActivity.java```) and you want the Pull-To-Refresh thing to be activated for the controlled view.

You can add your own controller id like this (without pullToRefresh) :

```
{          
    "myControllerId:{
                "iosClassName":"MyViewController",
                "androidClassName":"com.example.hello.activities.MyMainActivity"
            }
}
```
#### IOS code
If you want to test the Hello World code sample, just drag and drop the www folder in your xcode project.
You may have to adjust the controllers name.
In your controller header file, import "HPNativeBridgePullToRefreshViewController.h" and make the viewController inherit of this special controller made for pull to refresh...

```
#import <UIKit/UIKit.h>
#import "HPNativeBridgePullToRefreshViewController.h"
@interface ViewController : HPNativeBridgePullToRefreshViewController
@end
```

Then you need to adjust small things in the view controller : 
```

#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController



- (void)viewDidLoad
{

    	// Do any additional setup after loading the view, typically from a nib.
    self.isPullToRefreshActive=YES;
    self.pageName=@"index.html";
    
    [super viewDidLoad];

}

- (void)didReceiveMemoryWarning
{
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

- (NSString *)ressourcePath
{
    return [NSString stringWithFormat:@"%@%@",[[NSBundle mainBundle] resourcePath],@"/www/"];
}

@end
```
Declare your web folder's location, you need to override the ressourcePath method :
```
- (NSString *)ressourcePath
{
    return [NSString stringWithFormat:@"%@%@",[[NSBundle mainBundle] resourcePath],@"/www/"];
}
```
You need to specify you want the pull-to-refresh to be activated at launch...
```
 self.isPullToRefreshActive=YES;
```
... and the page you want to load :
```
self.pageName=@"index.html";
```
by default index.html should be loaded if you don't specify any page.

####Web part

This is what you will need :

```
<body>
        <script type="text/javascript" src="js/zepto.js"></script>
        <script type="text/javascript" src="js/nativeBridge/nativeBridge.js"></script>
 
            <p>Pull to refresh</p>

        <script>
            Zepto(function($){
                
                nativeBridge.init({                    	
                    events:{
                        "pullToRefreshRefresh" : function(event){
                            nativeBridge.log('Refresh');                           
                            nativeBridge.sendCallback(event);
                            var hellos=new Array("Hello !","Refreshing !","Great !","Fast !", ";-)");
                            var elemlength = hellos.length;
                            var randomnum = Math.floor(Math.random()*elemlength);
                            var randomitem = hellos[randomnum];
                            $('p').html(randomitem);
                        }
                    }
                });
       
            });
       
        </script>
     
    </body>

```
You need to initiate Cobalt with a pull-to-refresh event with this code :

```
nativeBridge.init({                    	
                    events:{
                        "pullToRefreshRefresh" : function(event){
                                                   }
                    }
```

Last but not least, if you want to tell the native side that the action is finished, assign a callback :
```
nativeBridge.init({                    	
                    events:{
                        "pullToRefreshRefresh" : function(event){
                            //Do whatever you want !
                            nativeBridge.sendCallback(event);
                        }
                    }
```

It should work !