User Profile
---

The API uses the user profile for optimizing the advertisement target. 
We estimate most of the data but if you wish to set some information, you just need to use the lines bellow to save a new profile for your user.

You can set an age range or birth date, and the gender in the UserProfile, and we will use this data in our AdRequests.

```objective-c
ILMUserProfile *userProfile = [[ILMUserProfile alloc] initWithMinAge:<MinAge> andMaxAge:<MaxAge> andGender:<ILMGenderMale | ILMGenderFemale | ILMGenderUndefined>];
[userProfile saveAsDefaultUserProfile];
```
>Important: To use the default UserProfile you may want set it on custom requests to load the ad
```objective-c
ILMAdRequest *request = [[ILMAdRequest alloc] init];
...
request.userProfile = [ILMUserProfile defaultsUserProfile];
[adView loadAdWithRequest:request];
[adView loadAdWithRequest:request];
```
> Or:
```objective-c
[adView loadAd];

```


##Location

The API uses the user location for optimizing the advertisement target.
You can refuse the location requests by utilizing the following lines on the initialization
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [...]
    ILMOptions *options = [[ILMOptions alloc] init];
    [options setLocationEnabled:NO]; // YES by default
    [...]
}

```

> The API performs a single GPS request at it's initialization to reduce the delay for the first advertisement request. If you wish to remove it (it may cause the first request to be made without location)
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [...]
    ILMOptions *options = [[ILMOptions alloc] init];
    [options setLocationRequestAtStartEnabled:NO]; //YES by default
    [...]
}
```