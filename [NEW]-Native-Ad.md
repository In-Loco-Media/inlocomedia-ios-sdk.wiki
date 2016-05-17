Native ads are advertisements that allow you to customize them according to the look and feel of your application.

> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

In general, native ads have a combination of the following elements:

* **Title** (UILabel class)
* **Description** (UILabel class)
* **Highlight text** (UILabel class)
* **Icon** (ILMWebImageView class)
* **Content image** (ILMWebImageView class)
* **Button** (UIButton class)

There are 2 predefined types of Native Ad: Small, Large.

  * **ILMAdTypeNativeAdSmall**
  * **ILMAdTypeNativeAdLarge**
    
Each type disposes the elements in a different way.
The default xib (the one used on AdSamples) file contains the necessary data for the view to be shown. You are free to rearrange the elements position, change color, text, or any visual attribute that you like. A valid xib will have at least the **Title** and one of the **Images** (Content or Icon).

> **You should not change any element view class.**

## Complete Ads Bundle
####[Download here] [complete_bundle]
You need to download the bundle to get the images and xib if you want to use our samples native ads. You can **[download][complete_bundle]** the complete bundle for all native ad types, or each of them individually (in the links below). The bundle contains the xib file for each ad style and some images as the default styles.

## Native Small Bundle
####[Download here] [native_small_bundle]
![native_small_guideline]

## Native Large Bundle
####[Download here] [native_large_bundle]
![native_large_guideline]

## Quick usage:

Download the [Native Large][native_large_bundle] bundle above for this example, extract the zip file, and drag the folder to your project to import the xib and dependencies.

```objective-c
- (void)viewDidLoad
{
    ILMAdView *nativeAdView = [[ILMAdView alloc] initWithNativeAdType:ILMAdTypeNativeAdSmall andNibName:@"NativeLarge"];
    [nativeAdView loadAd];    
    [self.view addSubview:nativeAdView];

    //Add auto-layout if necessary
    adView.translatesAutoresizingMaskIntoConstraints = NO;
    [self.view addConstraints:[NSLayoutConstraint constraintsWithVisualFormat:@"H:|[adView]|"
                                                                      options:0
                                                                      metrics:nil
                                                                        views:views]];
    [self.view addConstraint:[NSLayoutConstraint constraintWithItem:adView
                                                          attribute:NSLayoutAttributeHeight
                                                          relatedBy:0
                                                             toItem:self.view
                                                          attribute:NSLayoutAttributeHeight
                                                         multiplier:0.6
                                                           constant:0]];
} 
```
 
### Listening to the view delegate methods

```objective-c
@interface ViewController () <ILMAdViewDelegate> //Delegate to listen to the callback methods
@end

@implementation ViewController

- (void)viewDidLoad
{
    ILMAdView *nativeAdView = [[ILMAdView alloc] initWithNativeAdType:ILMAdTypeNativeAdSmall andNibName:@"NativeLarge"];
    [nativeAdView setDelegate:self];
    [nativeAdView loadAd];
    [self.view addSubview:nativeAdView];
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

You can load the advertisements using only the Interface Builder.
For that, you must put a UIView on your storyboard/xib file, set its custom class to ILMAdView and set the required User Defined Runtime Attributes: adTypeKey and the nibName. You can also set the loadOnAwake property, which makes the AdView load automatically when it gets on the screen.

####Important Attributes when Using Interface Builder

  adTypeKey: Key for setting the ad type directly on the Interface Builder
  loadOnAwake: If true, the view will load itself on the view 'awakeFromNib' method
  nibName: The name of the .xib file that contains the layout for the Native Ad

####AdTypeKeys

Since the AdViewType is an enum, and using numbers to represent each type would be hard to use, we have the AdTypeKey to set the AdType in the Interface Builder.

  * ILMAdTypeNativeAdSmall: adTypeKey = **native_small**
  * ILMAdTypeNativeAdLarge: adTypeKey = **native_large**

> Remember to set the UIView size for the expected xib size, or use auto-layout correctly.

##Example

[![xib_native_ad_with_interface_builder_example]][xib_native_ad_with_interface_builder_example]
[![native_ad_xib_example]][native_ad_xib_example]

<Links>

[complete_bundle]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/InLocoMediaAdsCompleteBundle.zip
[native_small_bundle]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/InLocoMediaNativeAdLageBundle.zip
[native_large_bundle]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/InLocoMediaNativeAdSmallBundle.zip

[native_small_guideline]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_small_guideline.png
[native_large_guideline]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_large_guideline.jpeg

[xib_native_ad_with_interface_builder_example]:https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_interface_build_example.png
[native_ad_xib_example]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_xib_example.png