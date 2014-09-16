A Display Ad is a view that shows an image only Advertisement. Currently, there are 4 formats of Display Ads, each one with a different dimension.
> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

## Types

  * **UBEAdTypeDisplayAdBannerSmall**
  * **UBEAdTypeDisplayAdBannerLarge**
  * **UBEAdTypeDisplayAdTile**
  * **UBEAdTypeDisplayAdFullScreen**

### Small Banner
![display_ad_banner_small_guideline]

### Large Banner
![display_ad_banner_large_guideline]

### Tile
![display_ad_tile_guideline]

### Fullscreen
![display_ad_full_screen_guideline]

### Quick usage:

```objective-c
#import <UbeeAPI/Ubee.h>

- (void)viewDidLoad
{
    UBEDisplayAdView *adView = [[UBEDisplayAdView alloc] initWithFrame:CGRectMake(0, 0, 320, 50)];
    [adView setAdType:UBEAdTypeDisplayAdBannerSmall];
    [adView loadAd];
    [self.view addSubview:adView];
}
```
####If you wish to listen to the view delegate methods

```objective-c 
#import <UbeeAPI/Ubee.h>

@interface ViewController () <UBEAdViewDelegate> 
@end

@implementation ViewController

- (void)viewDidLoad
{
    UBEDisplayAdView *adView = [[UBEDisplayAdView alloc] initWithFrame:CGRectMake(0, 0, 320, 50)];
    [adView setAdType:UBEAdTypeDisplayAdBannerSmall];
    [adView setDelegate:self];
    [adView loadAd];
    [self.view addSubview:adView];
}

- (void)ubeAdViewDidReceiveAd:(UBEAdView *)adView 
{
    //Called when the view has received an advertisement and will load the image
}
- (void)ubeAdView:(UBEAdView *)adView didFailToReceiveAdWithError:(UBEError *)error 
{
    //Called when the ad request has failed.
}
- (BOOL)ubeAdViewWillPerformClick:(UBEAdView *)adView 
{
    //This will be called after the view is clicked and before the click action is performed

    return YES; //Returns YES if you allow the click action to be performed, NO otherwise.
}

@end
```

---
Using Interface Builder
==

You can load the advertisements using the Interface Builder.
For that, you must put a UIView on your storyboard/xib file, set it's custom class to UBEDisplayAdView and set the required User Defined Runtime Attribute: adTypeKey. You can also set the loadOnAwake property, which makes the AdView load automatically when it gets on the screen.

####Important Attributes when Using Interface Builder

	adTypeKey: Key for setting the ad type directly on the Interface Builder
	loadOnAwake: If true, the view will load itself on the view 'awakeFromNib' method
	
##AdTypeKeys

Since the AdViewType is an enum, and using numbers to represent each type would be hard to use, we have the AdTypeKey to set the AdType in the Interface Builder.

  * UBEAdTypeDisplayAdBannerSmall: adTypeKey = **display_banner_small**
  * UBEAdTypeDisplayAdBannerLarge: adTypeKey = **display_banner_large**
  * UBEAdTypeDisplayAdFullScreen: adTypeKey = **display_full_screen**
  * UBEAdTypeDisplayAdTile: adTypeKey = **display_tile**
  
> Remember to set the UIView size for the expected xib size.

[![Image][display_banner_small_example]][display_banner_small_example]


Aditional Configuration Parameters
---

- **AutoRefresh**: The *AdvertisementView* has an auto-refresh functionality. You can set a time interval in seconds to make the view automatically load new advertisements. It must be a value between 30 and 120 seconds.
    > Default Value: 30 seconds refresh time.

- **LoadOnAwake**: Enable the *AdvertismentView* to load a new advertisement automatically when it's attached to the window.
    > Default Value: false

- **Timeout**: You can set a timeout in seconds to request the ad. (Máximum time to check if there is any ad available)
    > Default Value: 15 seconds

## Usage:

```java 
UBEDisplayAdView adView = [...];

//Sets the AdView request timeout. This timeout is only for searching if there is Ads Available.
[adView setRefreshInterval:kUBEAdRequestTimeout] //Default 15 seconds.

//Auto Refresh
[adView setRefreshInterval:kUBEAdRefreshIntervalMin]; //30 seconds

//Load on awake
[adView setLoadOnAwake:YES];

[...]
```

[display_ad_banner_small_guideline]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/display_ad_banner_small_guideline.png
[display_ad_banner_large_guideline]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/display_ad_banner_large_guideline.png
[display_ad_tile_guideline]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/display_ad_tile_guideline.png
[display_ad_full_screen_guideline]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/display_ad_full_screen_guideline.png

[display_banner_small_example]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/display_ad_with_interface_builder_example.png
[display_banner_small]: https://s3.amazonaws.com/mobile-api/images/display_banner_small.png "Display Banner Small Example"
[display_full_screen]: https://s3.amazonaws.com/mobile-api/images/display_full_screen.png "Display Full Screen Example"
[display_tile]: https://s3.amazonaws.com/mobile-api/images/display_tile.png "Display Tile Example"
[display_banner_large]: https://s3.amazonaws.com/mobile-api/images/display_banner_large.png "Display Banner Large Example"