A Notification Ad is a common system notification, the difference is that it is displayed when the user is near a Point Of Interest, even if the application is not running at the time.

> Important: The SDK creates notification that are displayed when the user approaches points of interest registered in the publisher's account. The notification click action should be implemented by the publisher as described in the code below.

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
    ILMOptions *options = [[ILMOptions alloc] init];
    
	[…]
	
    [InLocoMedia initWithOptions:options];    
    
    [InLocoMedia enableNotificationAds];    

    UILocalNotification *notification = launchOptions[UIApplicationLaunchOptionsLocalNotificationKey];
    if (notification) {
        ILMAdvertisement *advertisement = [InLocoMedia didReceivedNotification:notification];
        if (advertisement) {
            // The notification was clicked while the app was not running
            [self handleNotificationAdvertisement:advertisement];
        }
    }

    return YES;
}

- (void)application:(UIApplication *)application performFetchWithCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler
{
    [InLocoMedia applicationPerformFetchWithResult:^(UIBackgroundFetchResult fetchResult) {
        completionHandler(fetchResult);
    }];
}

- (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings
{
    [InLocoMedia applicationDidRegisterUserNotificationSettings];
}

- (void)applicationDidBecomeActive:(UIApplication *)application
{
    [InLocoMedia applicationDidBecomeActive];
}

- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification
{
    ILMAdvertisement *advertisement = [InLocoMedia didReceivedNotification:notification];
    if (advertisement) {
        // This method is called when your app receives a notification while running in background
        // or when the notification is clicked while the app is running in background
        [self handleNotificationAdvertisement:advertisement];
    }
}

- (void)handleNotificationAdvertisement:(ILMAdvertisement *)advertisement
{
    /*
        A Notification Ad was clicked or it was received while the app was running.
        Implement here what your app should do.
        I.e. open a dialog, the browser, a movie or another view controller.
    */
}

```
> - Tip: The advertisement contains the property url that is the content that was set on the notification url parameter.

> - Important: The Notification Ads utilizes Background Fetch and Significant Location Updates. If your app requires any of these features, it may not work properly as the API may require to activate or deactivate them.

> - In development mode the minimum interval between notification requests is set to 15 seconds.

> - Tip: To simulate a Background Fetch update, with a connected device or simulator, select XCode Menu -> Debug -> Simulate Background Fetch

> - Tip: To simulate significant location changes in the simulator, select iOS Simulator Menu -> Debug -> Location -> Freeway Drive