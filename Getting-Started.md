* Create your application [**here**] [create_app] (You will need to have an account to do that)
* Download the .framework [**here**] [framework]

####Dependencies:
* AdSupport.framework
* CoreLocation.framework
* SystemConfiguration.framework
* UIKit.framework

####Add the framework:
 - In the project navigator, select the project or group within a project to which you want to add the framework.
 - Choose File > Add Files to “< App_Name >”.
 - Select the framework bundle, and click Add.
 
 > Tip: You can also add a framework to a project by dragging the framework bundle from a Finder window into the project in the project navigator.

####Linking the framework:
 - Select your application project to go to the project editor.
 - Select the *Build Settings* tab and find the "*Other Linker Flags*" build setting.
 - Add the flag -ObjC to this build setting’s value if it is not already present.
![linking framework] [link_framework_tutorial_image]

####Importing the framework:
```objective-c
#import <UbeeAPI/Ubee.h>
```

##Initializating
You will need to use your application id (app_id) and secret (app_secret) that you received when you created your application [**here**] [application_list].
Just add the line below in the **application:didFinishLaunchingWithOptions:** method of the **AppDelegate**.

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    UBEOptions *options = [[UBEOptions alloc] init];

    //Your production key and secret
    [options setAdsProductionKey:<Your_App_Key>
                       andSecret:<Your_App_Secret>];
                       
    //Your development key and secret
    [options setAdsDevelopmentKey:<Your_App_Development_Key>
                        andSecret:<Your_App_Development_Secret>];

    //Development mode activated, remember to set YES for Production
    [options setProductionEnvironment:NO];
    
    //Verbose mode activated, remember to set NO for production
    [options setLogEnabled:YES];
    
    [Ubee initWithOptions:options];
    ...
}
```

Testing
===
###Development Enviroment
- We use two keys, one for production and one for development.
- The method **setProductionEnvironment:** in the **UBEOptions** determines which key will be used.
- If it's on development, we will show only the default advertisements of the system and will registrate neither visualizations nor clicks.
- Remember to set your application to production before publishing, otherwise no real advertisement will be shown.

Advertisement Types
===
Currently, the Ubee library offers 3 types of mobile advertisment:

1. [**Display Ads**] [display_ads]
2. [**Native Ads**] [native_ads]
3. [**Notification Ads**] [notification_ads]
4. [**Interstitial Ads**] [interstitial_ads]

## Examples
* See the Example Project [**here**] [example_project]

###Show logs
- You can enable the verbose mode by the **setLogEnabled:** method in the **UBEOptions**.
- If enabled, all Ubee API log messages will be written in the Console.
- By default, the verbose mode is disabled.


> You can now go back to the [main page] (https://github.com/ubee/Ubee-Ads-Example-IOS/wiki/Home) and check our advertisement types

<Links> 
[native_ads]: https://github.com/ubee/Ubee-Ads-Example-IOS/wiki/Native-Ads
[display_ads]: https://github.com/ubee/Ubee-Ads-Example-IOS/wiki/Display-Ads
[notification_ads]: https://github.com/ubee/Ubee-Ads-Example-IOS/wiki/Notification-Ads
[framework]: https://s3.amazonaws.com/mobile-api/IOS/1.2/UbeeAPI.framework.zip
[example_project]: https://github.com/ubee/Ubee-Ads-Example-IOS
[create_app]: http://ads.ubee.in/publisher/application/new
[link_framework_tutorial_image]: https://developer.apple.com/library/ios/technotes/iOSStaticLibraries/Art/buildSettings.png "Linking Framework Example"
[application_list]: http://ads.ubee.in/publisher#campanhas
[framework_without_ad_support]: https://s3.amazonaws.com/mobile-api/IOS/1.2/NoAdSupport/UbeeAPI.framework.zip
