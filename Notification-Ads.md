A Notification Ad is a common system notification, the difference is that it is displayed when the user is near a Point Of Interest, even if the application is not running at the time.

##Usage

####Capabilities
For the Notification Ads to work properly, the following Background Modes should be activated at your app Capabilities configuration:
- Location Update
- Background Fetch


####Info.plist
At the Info.Plist create a new property with the Key "NSLocationAlwaysUsageDescription" and a description text for requesting the user location in background.


####Code
Add the following lines in your AppDelegate file.

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    UBEOptions *options = [[UBEOptions alloc] init];
    
	[…]
	
    [Ubee initWithOptions:options];    
    
    [Ubee enableNotificationAds];    

    UILocalNotification *notification = launchOptions[UIApplicationLaunchOptionsLocalNotificationKey];
    if (notification) {
        UBEAdvertisement *advertisement = [Ubee didReceivedNotification:notification];
        if (advertisement) {
            //App was launched by the notification
        }
    }

    return YES;
}

- (void)application:(UIApplication *)application performFetchWithCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler
{
    [Ubee applicationPerformFetchWithResult:^(UIBackgroundFetchResult fetchResult) {
        completionHandler(fetchResult);
    }];
}

- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification
{
    UBEAdvertisement *advertisement = [Ubee didReceivedNotification:notification];
    if (advertisement) {
        //App received the notification while in inactive state
    }
}

```
> - Tip: The advertisement contains the property url that is the content that was set on the notification url parameter.

> - Important: The Notification Ads utilizes Background Fetch and Significant Location Updates. If your app requires any of these features, it may not work properly as the API may require to activate or deactivate them.

> - In development mode the minimum interval between notification requests is set to 15 seconds.

> - Tip: To simulate a Background Fetch update, with a connected device or simulator, select XCode Menu -> Debug -> Simulate Background Fetch

> - Tip: To simulate significant location changes in the simulator, select iOS Simulator Menu -> Debug -> Location -> Freeway Drive