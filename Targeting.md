AdRequest
===

When a AdView or a InterstitialAd is being loaded, you can pass an AdRequest to include additional parameters. You can save the AdRequest, and it will be used in all requests your app execute.

To save a new profile, all you need to do is follow the lines bellow:

```objective-c
    UBEAdRequest *adRequest = [[UBEAdRequest alloc] init];
    [adRequest saveAsDefaultAdRequest];
```

And to reset the saved request, just use the piece of code bellow
```objetive-c
    [UBEAdRequest resetDefaultAdRequest]
```


UserProfile
---

The API uses the user profile for optimizing the advertisement target. 
We estimate most of the data but if you wish to set some information, you just need to use the lines bellow to save a new profile for your user.

You can set both the age and the gender for the AdRequest target.

```objective-c
    UBEAdRequest *adRequest = [[UBEAdRequest alloc] init];
    UBEUserProfile *profile = [[UBEUserProfile alloc] initWithAge:<Age> andGender:<UBEGenderMale | UBEGenderFemale | UBEGenderUndefined>];
    [adRequest setUserProfile:userProfile];
    [adRequest saveAsDefaultAdRequest];
```


##Location

The API uses the user location for optimizing the advertisement target.
You can refuse the location requests by utilizing the following lines on the initialization
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [...]
    UBEOptions *options = [[UBEOptions alloc] init];
    [options setLocationEnabled:NO]; // YES by default
    [...]
}

```

> The API performs a single GPS request at it's initialization to reduce the delay for the first advertisement request. If you wish to remove it (it may cause the first request to be made without location)
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [...]
    UBEOptions *options = [[UBEOptions alloc] init];
    [options setLocationRequestAtStartEnabled:NO]; //YES by default
    [...]
}
```