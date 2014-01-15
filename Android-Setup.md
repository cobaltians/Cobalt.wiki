# Installation

How to create a new Android project ?

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/clone_img.png?raw=true)  

Clone the repository in your desktop. From cobaltians/cobalt repo, click the clone in Desktop button.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/Import_existing_code_android.png?raw=true)

Create a new Android in eclipse.  Once your project is created, import the Cobalt framework in your workspace.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/properties_android.png?raw=true)

Then right click on your Android project and choose properties.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/library_android.png?raw=true)

You should get access to some settings, select Android and click the add button in the library field.
You are now ready to use Cobalt framework !

# HelloWorld

This section's goal is to teach you how to make a simple hello world project, feel free to download the source code from github (it is included in the .zip).

The app will consist in display a message each time you "pull-to-refresh" the view.

You first have to complete the steps described in the installation section.


###The web root folder

This folder contains the web part of the application, web pages, styles, javascript libraries. As it is an essential part of the application, we let you define your own folders hierarchy.

Let's start by adding the www folder in the project assets folder as our web root folder and some files in.

![Image](https://raw.github.com/wiki/cobaltians/cobalt/pictures/project_tree_android.png?raw=true) 

####cobalt.conf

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
It means that the default view controller for Android id ... ```MainActivity.java``` ( for IOS it's ```ViewController.m```) and you want the Pull-To-Refresh thing to be activated for the controlled view.

You can add your own controller id like this (without pullToRefresh) :

```
{          
    "myControllerId:{
                "iosClassName":"MyViewController",
                "androidClassName":"com.example.hello.activities.MyMainActivity"
            }
}
```
####Android code

You need an activity and a fragment to get the hello world working.
The activity only job is to call the fragment, it must extends HTMLActivity :

```

public class MainActivity extends HTMLActivity {

	
	protected HTMLFragment getFragment(){
		
		return new MainFragment();
				
	}

}

```

All the native intelligence is in the Fragment, it must extends HTMLPullToRefreshFragment.
######getLayoutToInflate()

Define a layout:

```
@Override
	protected int getLayoutToInflate()
	{
		return R.layout.activity_main;
         }

```

       	
######onCreateView()
First, you need to define where the web folder (www for instance) is located whith the ressourcePath variable
and then load the right page.

```
	@Override
	public View onCreateView(LayoutInflater inflater, ViewGroup container,
			Bundle savedInstanceState) {

		View view = super.onCreateView(inflater, container, savedInstanceState);
		//Getting the first web page from assets
		this.ressourcePath = "www/";
		if(!webviewContentHasBeenLoaded)
		{
			loadFileContentFromAssets(this.ressourcePath, (this.pageName != null) ? this.pageName : "index.html");
		}
		
		return view;
}


##### debug

to enable debug, add

	@Override
	public void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		enableLogging(true);		
	}


	
```
####Web part

This is what you will need :

```
<body>
        <script type="text/javascript" src="js/zepto.js"></script>
        <script type="text/javascript" src="js/cobalt/cobalt.js"></script>
 
            <p>Pull to refresh</p>

        <script>
            Zepto(function($){
                
                cobalt.init({                    	
                    events:{
                        "pullToRefresh" : function(data, callback){
                            cobalt.log('Refresh');                           
                            cobalt.sendCallback(callback);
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
cobalt.init({                    	
                    events:{
                        "pullToRefreshRefresh" : function(event){
                                                   }
                    }
```

Last but not least, if you want to tell the native side that the action is finished, assign a callback :
```
cobalt.init({                    	
                    events:{
                        "pullToRefreshRefresh" : function(event){
                            //Do whatever you want !
                            cobalt.sendCallback(event);
                        }
                    }
```

It should work !