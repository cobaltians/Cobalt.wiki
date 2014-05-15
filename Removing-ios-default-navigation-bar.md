In you want to remove the default navigation bar of your view, you have to write some native code. Locate the viewDidLoad function of the view controller and add the bolded line at the end of the function.

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view from its nib.
    
    **[self.navigationController setNavigationBarHidden:YES];**
}
```

### This will be configurable in the cobalt.conf file in a next release.