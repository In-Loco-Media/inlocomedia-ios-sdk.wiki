Requirements:
===
* Xcode 5.1 or higher
* Deployment target of 7.0 or higher

Frameworks:
---
* AdSupport Framework
* CoreLocation Framework
* Foundation Framework
* SystemConfiguration Framework
* UIKit Framework
* CoreTelephony Framework
* EventKit Framework
* EventKitUI Framework
* MediaPlayer Framework

1. Register your APP
===
* Create your application [**here**] [create_app] (You will need to have an account to do that)

2. Adding the SDK to your project
===

2a. Using CocoaPods
---
> CocoaPods manages library dependencies for your Xcode projects and is the recommended approach for deploying the InLocoMedia iOS SDK. If you do not know about it, check the [installation guide][cocoapods].

```cocoapods
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '7.0'

pod 'InLocoMedia-Ads-SDK', '~> 2.3.1'
```

2b. Using the SDK download
---
* Download the .framework [**here**] [framework]
* In the project navigator, select the project or group within a project to which you want to add the framework.
* Choose File > Add Files to “< App_Name >”.
* Select the framework bundle, and click Add.
 
 > Tip: You can also add a framework to a project by dragging the framework bundle from a Finder window into the project in the project navigator.

####Linking the framework:
 - Select your application project to go to the project editor.
 - Select the tab 'All'.
 - Select the *Build Settings* tab and find the "*Other Linker Flags*" build setting.
 - Add the flag -ObjC to this build setting’s value if it is not already present.
![linking framework] [link_framework_tutorial_image]
 - Set the "*Enable Bitcode*" build setting to *NO*
![enable_bitcode]

3. Enabling Location on your APP
===

Some of our Ads needs CoreLocation for targeting. Since IOS 8 update, it's necessary to add one of the following keys to your Info.plist file:
* **NSLocationWhenInUseUsageDescription**
* **NSLocationAlwaysUsageDescription**

> The value for the key is the message that will pop up on your user screen when asking them to allow the app to use Location. For more info, check the Apple CoreLocation [documentation][CoreLocationDocumentation] page.

4. Initializating
===
You will need to use your application id (app_id) that you received when you created your application [**here**] [application_list].
Just add the line below in the **application:didFinishLaunchingWithOptions:** method of the **AppDelegate**.

```objective-c
#import <InLocoMediaAPI/InLocoMedia.h>

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    ILMOptions *options = [[ILMOptions alloc] init];

    //Verbose mode activated, remember to set NO for production
    [options setLogEnabled:YES];
    
    //Development mode activated
    [options setDevelopmentDevices:@[<your_devices_UUIDs_strings>]];
    
    //Your production ads key
    [options setAdsKey:@"<your_app_id>"];
    
    //Init our framework
    [InLocoMedia initWithOptions:options];
    ...
}
```

Testing
===
###Development Enviroment
- When method **setDevelopmentDevices:** is set in the **ILMOptions** all devices added  are going to run in development mode. In this state, only demonstration advertisements will be sent.
Please use this development mode for your test devices.
```objective-c
[options setDevelopmentDevices:@[<your_devices_UUIDs_strings>]]; //Development mode enabled
```
> Remember to deactivate the flag before publishing, otherwise no real advertisement will be shown.


Displaying Ads
===
Once you've completed the above steps, you can start displaying ads in your application by following the simple instructions on the ad types bellow:

1. **[[Display Ads|Display-Ads]]**
2. **[[Interstitial Ads|Interstitial-Ads]]**
3. **[[Native Ads|Native-Ads]]**
3. **[[Native Ads in TableViews|Native-Ads-in-TableViews]]**
4. **[[Notification Ads|Notification-Ads]]**

Samples
===
* See the Example Project (It's already included on this repository, it's at samples/Inlocomedia-Ads-Sample/)

Verbose Mode
===
- You can enable the verbose mode by the **setLogEnabled:** method in the **ILMOptions**.
- If enabled, all SDK log messages will be written in the Console.
- By default, the verbose mode is disabled.

> You can now go back to the [main page] (https://github.com/In-Loco-Media/inlocomedia-ios-sdk/wiki) and check our advertisement types


<Links> 
    
[framework]: https://s3.amazonaws.com/mobile-api/IOS/v2/Release+Files/2.2/2.2.1/InLocoMediaAPI-2.2.1.zip
[create_app]: https://accounts.inlocomedia.com/publishers/applications/new
[link_framework_tutorial_image]: https://developer.apple.com/library/mac/qa/qa1490/Art/qa1490_other_linker_flags_xcode_5.png "Linking Framework Example"
[enable_bitcode]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/Enable+Bitcode.png
[application_list]: http://accounts.inlocomedia.com/publisher#campanhas
[CoreLocationDocumentation]: https://developer.apple.com/library/ios/documentation/CoreLocation/Reference/CLLocationManager_Class/index.html#//apple_ref/occ/instm/CLLocationManager/requestWhenInUseAuthorization
[cocoapods]: http://guides.cocoapods.org/using/getting-started.html