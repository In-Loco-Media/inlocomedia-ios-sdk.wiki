A Notification Ad is a common system notification, the difference is that it is displayed when the user is near a Point Of Interest, even if the application is not running at the time.

##Usage
Add the following lines in your AppDelegate file.


```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    UBEOptions *options = [[UBEOptions alloc] init];
    
	[…]
	
    [Ubee initWithOptions:options];    
    
    [Ubee enableNotificationAds:YES];    

    UILocalNotification *notification = launchOptions[UIApplicationLaunchOptionsLocalNotificationKey];
    if (notification) {
        UBEAdvertisement *advertisement = [Ubee didReceivedNotification:notification];
        if (advertisement) {
            //App was launched by the notification
        }
    }

    return YES;
}

- (void)applicationDidEnterBackground:(UIApplication *)application
{
    [Ubee applicationDidEnterBackground];
}

- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification
{
    UBELog(@"Did Receive Local notification");
    UBELogFile(@"Did Receive Local notification");
    UBEAdvertisement *advertisement = [Ubee didReceivedNotification:notification];
    if (advertisement) {
        //App received the notification while in inactive state
    }
}

```
> Tip: The advertisement contains the property url that is the content that was set on the notification url parameter.