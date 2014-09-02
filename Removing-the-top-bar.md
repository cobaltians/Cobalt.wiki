If you want to remove the top bar from your view, you have to write some native code.
This will be configurable in [cobalt.conf](cobalt.conf) file in a next release.

##On iOS

Locate the viewDidLoad function of the view controller and add the following line of code at the end of the function

```
[self.navigationController setNavigationBarHidden:YES];
```

in order to make it looks like something like that

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view from its nib.
    
    [self.navigationController setNavigationBarHidden:YES];
}
```

##On Android

Override the `onCreate` method of your `CobaltActivity`, get the ActionBar and hide it this way : 

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        ActionBar actionBar = getActionBar();
        if (actionBar != null) actionBar.hide();
    }