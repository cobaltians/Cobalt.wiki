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

If you want to test the Hello World code sample, just drag and drop the www folder in your xcode project.
You may have to adjust the controllers name.
In your controller header file, import "HPNativeBridgePullToRefreshViewController.h" and make the viewController inherit of this special controller made for pull to refresh...

```
#import <UIKit/UIKit.h>
#import "HPNativeBridgePullToRefreshViewController.h"
@interface ViewController : HPNativeBridgePullToRefreshViewController
@end
```
