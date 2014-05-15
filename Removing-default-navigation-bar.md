In you want to remove the default navigation bar of your view, you have to write some native code.

##On iOs

Locate the viewDidLoad function of the view controller and add the following line of code at the end of the function

```
[self.navigationController setNavigationBarHidden:YES];
```

in order to make it look like something like that

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view from its nib.
    
    [self.navigationController setNavigationBarHidden:YES];
}
```

This will be configurable in the cobalt.conf file in a next release.

##On Android

TODO