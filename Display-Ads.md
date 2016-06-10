A Display Ad is a view that shows an image only Advertisement. Currently, there are 4 formats of Display Ads, each one with a different dimension.
> After the advertisement is clicked, an url will be opened. For more info about it, read the [[Deeplink|Deeplink]] page

## Types

* Small Banner (320 x 50)
* Small Banner Landscape (480 x 32)
* Large Banner (320 x 100)
* Full Banner IAB (468 x 60)
* Banner Tablet (728 x 90)
* Fullscreen (320 x 480)
* Fullscreen Landscape (480 x 320)
* Fullscreen Tablet (768 x 1024)
* Fullscreen Tablet Landscape (1024 x 768)
* Tile (240 x 240)
* Medium Rectangle (300 x 250)
* SmartBannerPortrait
* SmartBannerLandscape

SmartBanner
---
Smart banners will show a full-width banner on any device.

For the SmartBannerPortrait, the height will be either 50 pixels on iPhone/iPod or 90 pixels on Ipad.

For the SmartBannerLandscape, the height will be either 32 pixels on iPhone/iPod or 90 pixels on Ipad. 

When an image ad won't take up the entire allotted space for the banner, we'll center the image and use a textile filler (see image) to fill up the remaining space. 

![smart_banner_example]

### Quick usage:

```objective-c
#import <InLocoMediaAPI/InLocoMedia.h>

- (void)viewDidLoad
{
    ILMAdView *adView = [[ILMAdView alloc] initWithDisplayAdType:ILMAdTypeDisplayAdBannerSmall];
    [adView loadAd];
    [self.view addSubview:adView];
}
```
####If you wish to listen to the view delegate methods

```objective-c 
#import <InLocoMediaAPI/InLocoMedia.h>

@interface ViewController () <ILMAdViewDelegate> 
@end

@implementation ViewController

- (void)viewDidLoad
{
    ILMAdView *adView = [[ILMAdView alloc] initWithDisplayAdType:ILMAdTypeDisplayAdBannerSmall];
    [adView setDelegate:self];
    [adView loadAd];
    [self.view addSubview:adView];
}

- (void)ilmAdViewDidReceiveAd:(ILMAdView *)adView 
{
    //Called when the view has received an advertisement and will load the image
}
- (void)ilmAdView:(ILMAdView *)adView didFailToReceiveAdWithError:(ILMError *)error 
{
    //Called when the ad request has failed.
}
- (BOOL)ilmAdViewWillPerformClick:(ILMAdView *)adView 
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
For that, you must put a UIView on your storyboard/xib file, set it's custom class to ILMAdView and set the required User Defined Runtime Attribute: adTypeKey. You can also set the loadOnAwake property, which makes the AdView load automatically when it gets on the screen.

####Important Attributes when Using Interface Builder

	adTypeKey: Key for setting the ad type directly on the Interface Builder
	loadOnAwake: If true, the view will load itself on the view 'awakeFromNib' method
	
##AdTypeKeys

Since the AdViewType is an enum, and using numbers to represent each type would be hard to use, we have the AdTypeKey to set the AdType in the Interface Builder.

  * ILMAdTypeDisplayAdBannerSmall: adTypeKey = **display_banner_small**
  * ILMAdTypeDisplayAdBannerSmallLandscape: adTypeKey = **display_banner_small_landscape**
  * ILMAdTypeDisplayAdBannerTablet: adTypeKey = **display_banner_small_tablet**
  * ILMAdTypeDisplayAdSmartBannerPortrait: adTypeKey = **display_smart_banner_portrait**
  * ILMAdTypeDisplayAdSmartBannerLandscape: adTypeKey = **display_smart_banner_landscape**
  * ILMAdTypeDisplayAdBannerLarge: adTypeKey = **display_banner_large**
  * ILMAdTypeDisplayAdTile: adTypeKey = **display_tile**
  * ILMAdTypeDisplayAdFullBannerIAB: adTypeKey = **display_banner_full_iab**
  
[[Image][display_banner_small_example]][display_banner_small_example]


Aditional Configuration Parameters
---

- **AutoRefresh**: The *AdvertisementView* has an auto-refresh functionality. You can set a time interval in seconds to make the view automatically load new advertisements. It must be a value between 30 and 120 seconds.
    > Default Value: 30 seconds refresh time.

- **LoadOnAwake**: Enable the *AdvertismentView* to load a new advertisement automatically when it's attached to the window.
    > Default Value: false

- **Timeout**: You can set a timeout in seconds to request the ad. (Máximum time to check if there is any ad available)
    > Default Value: 15 seconds

## Usage:

```objective-c  
ILMAdView adView = [...];

//Sets the AdView request timeout. This timeout is only for searching if there is Ads Available.
[adView setRefreshInterval:kILMAdRequestTimeout] //Default 15 seconds.

//Auto Refresh
[adView setRefreshInterval:kILMAdRefreshIntervalMin]; //30 seconds

//Load on awake
[adView setLoadOnAwake:YES];

[...]
```
[smart_banner_example]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/smart_banner_example.png

[display_banner_small_example]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/display_ad_with_interface_builder_example.png
[display_banner_small]: https://s3.amazonaws.com/mobile-api/images/display_banner_small.png "Display Banner Small Example"
[display_full_screen]: https://s3.amazonaws.com/mobile-api/images/display_full_screen.png "Display Full Screen Example"
[display_tile]: https://s3.amazonaws.com/mobile-api/images/display_tile.png "Display Tile Example"
[display_banner_large]: https://s3.amazonaws.com/mobile-api/images/display_banner_large.png "Display Banner Large Example"