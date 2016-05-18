A Notification Ad is a common system notification, the difference is that it is displayed when the user is near a Point Of Interest, even if the application is not running at the time.

> Important: The SDK creates notification that are displayed when the user approaches points of interest registered in the publisher's account. We offer a default behavior to deal with recieved notifications, in which we simply open the url associated with the ad. Keep in mind that in case the app is foreground our default method will interrupt your user expirience and immediatly open the url, which we do not recommend. We strongly suggest that the notification click action should be implemented by the publisher as described in the code below.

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
        ILMAdvertisement *advertisement = [InLocoMedia didReceiveNotification:notification];
        if (advertisement) {
            // The notification was clicked while the app was not running
            [self handleNotificationAdvertisement:advertisement];
            /* You may use our default function to handle the click
            [InLocoMedia handleNotificationWithDefaultBackgroundBehavior:advertisement];
            */
        }
    }

    return YES;
}

- (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings
{
    [InLocoMedia applicationDidRegisterUserNotificationSettings];
}

- (void)applicationDidBecomeActive:(UIApplication *)application
{
    [InLocoMedia applicationDidBecomeActive];
}

- (void)application:(UIApplication *)application performFetchWithCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler
{
    [InLocoMedia applicationPerformFetchWithResult: ^(UIBackgroundFetchResult fetchResult) {
        completionHandler(fetchResult);
    }];
}

- (void)application:(UIApplication *)application performFetchWithCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler
{
    [InLocoMedia applicationPerformFetchWithResult:^(UIBackgroundFetchResult fetchResult) {
        completionHandler(fetchResult);
    }];
}

- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification
{
    ILMAdvertisement *advertisement = [InLocoMedia didReceiveNotification:notification];
    if (advertisement) {
        // This method is called when your app receives a click on a notification while running in background or foreground
        [self handleNotificationAdvertisement:advertisement];
        /* You may use our default function to handle the click only when the app is in background
        if (advertisement && [application applicationState] == UIApplicationStateBackground){
            [InLocoMedia handleNotificationWithDefaultBackgroundBehavior:advertisement];
        } else{
            [self handleNotificationAdvertisement:advertisement];
        }
        */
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
> - **Important**: The Notification Ads utilizes Background Fetch, Significant Location Updates and Region Monitoring (Geofencing). If your app requires any of these features, it may not work properly as the API may require to activate or deactivate them.

> - **Important**: In some cases, Apple may request an explanation[1] about the reason that your application is using the background location services. We strongly recommend that during the submission, you clarify in detail the purpose of using this service. Example: Imagine you have an app that offers discount coupons for restaurants. Depending on the time and current location, the application checks which registered restaurants are close to the user, sends a notification with the discount coupon. So, the user can use it or not.
Apple can not see this purpose during the review because the execution of this service depends on the context.
For the above example, a valid answer would be: *"I need to collect current location because my application sends to the user discount coupons for restaurants based on time and current location by using Region Monitoring and Significant Location Updates.”*

> - In development mode the minimum interval between notification requests is set to 10 seconds.

> - Tip: The advertisement contains the property url that is the content that was set on the notification url parameter.

> - Tip: To simulate a Background Fetch update, with a connected device or simulator, select XCode Menu -> Debug -> Simulate Background Fetch

> - Tip: To simulate significant location changes in the simulator, select iOS Simulator Menu -> Debug -> Location -> Freeway Drive

*[1] App Store Review Guidelines, [topic 4.5].*

[topic 4.5]: https://developer.apple.com/app-store/review/guidelines/#location