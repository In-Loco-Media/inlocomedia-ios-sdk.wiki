Native ads are advertisements that allow you to customize it according the look and feel of your application.

> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

In general, native ads have a combination of the following elements:

* **Title** (UBETitleLabel class)
* **Description** (UBEDescriptionLabel class)
* **Highlight text** (UBEHighlightLabel class)
* **Icon** (UBEIconImageView class)
* **Content image** (UBEContentImageView class)
* **Button** (UBEButton class)
* **Price** (UBEPriceLabel class)
* **OriginalPrice** (UBEOriginalPriceLabel class)
* **Percentage** (UBEDiscountLabel class)

There are 3 predefined types of Native Ad: Small, Large and Coupon.

  * **UBEAdTypeNativeAdSmall**
  * **UBEAdTypeNativeAdLarge**
  * **UBEAdTypeNativeAdCoupon**
    
Each type disposes the elements in a different way.
The default xib files of each contains the necessary data for the view to be shown. You are free to rearrange the elements position, change color, text, or any visual attribute that you like.

> **You can't change each element view class nor remove any of the elements.**

## Complete Ads Bundle
You need the bundle above for the images and xib that the each advertisement you use. You can **[download][complete_bundle]** the complete bundle for all ads, or just each of them individually (on the links bellow). It contains the nib file for each ad style and some images as the default style.

## Native Small Bundle
####[Download here] [native_small_bundle]
![native_small_guideline]

## Native Large Bundle
####[Download here] [native_large_bundle]
![native_large_guideline]

## Native Coupon Bundle
####[Download here]  [native_coupon_bundle]
(Contact-us if you want to choose this style: hi@ubee.in)
![native_coupon_guideline]

## Quick usage:

Download the [NativeLarge][native_large_bundle] bundle above (For the Example), extract the zip file, and drag the folder to your project to import the xib and dependencies.

```objective-c
- (void)viewDidLoad
{
    UBENativeAdView *nativeAdView = [[UBENativeAdView alloc] initWithFrame:CGRectMake(0, 0, 320, 335)];
    [nativeAdView setNibName:@"NativeLarge"];
    [nativeAdView setAdType:UBEAdTypeNativeAdLarge];
    [nativeAdView loadAd];    
    [self.view addSubview:nativeAdView];
}
```
 
### Listening to the view delegate methods

```objective-c
@interface ViewController () <UBEAdViewDelegate> //Delegate to listen to the callback methods
@end

@implementation ViewController

- (void)viewDidLoad
{
    UBENativeAdView *nativeAdView = [[UBENativeAdView alloc] initWithFrame:CGRectMake(0, 0, 320, 335)];
    [nativeAdView setDelegate:self];
    [nativeAdView setNibName:@"NativeLarge"];
    [nativeAdView setAdType:UBEAdTypeNativeAdLarge];
    [nativeAdView loadAd];
    [self.view addSubview:nativeAdView];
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

You can load the advertisements using only the Interface Builder.
For that, you must put a UIView on your storyboard/xib file, set it's custom class to UBENativeAdView and set the required User Defined Runtime Attributes: adTypeKey and the nibName. You can also set the loadOnAwake property, which makes the AdView load automatically when it gets on the screen.

####Important Attributes when Using Interface Builder

	adTypeKey: Key for setting the ad type directly on the Interface Builder
	loadOnAwake: If true, the view will load itself on the view 'awakeFromNib' method
	nibName: The name of the .xib file that contains the layout for the Native Ad

####AdTypeKeys

Since the AdViewType is an enum, and using numbers to represent each type would be hard to use, we have the AdTypeKey to set the AdType in the Interface Builder.

  * UBEAdTypeNativeAdSmall: adTypeKey = **native_small**
  * UBEAdTypeNativeAdLarge: adTypeKey = **native_large**
  * UBEAdTypeNativeAdCoupon: adTypeKey = **native_coupon**

> Remember to set the UIView size for the expected xib size.

##Example

[![xib_native_ad_with_interface_builder_example]][xib_native_ad_with_interface_builder_example]
[![native_ad_xib_example]][native_ad_xib_example]

<Links>

[complete_bundle]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Resources/UbeeAdsCompleteBundle.zip
[native_small_bundle]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Resources/UbeeNativeAdSmallBundle.zip
[native_large_bundle]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Resources/UbeeNativeAdLargeBundle.zip
[native_coupon_bundle]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Resources/UbeeNativeAdCouponBundle.zip

[native_small_guideline]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/native_ad_small_guideline.png
[native_large_guideline]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/native_ad_large_guideline.png
[native_coupon_guideline]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/native_ad_coupon_guideline.png

[xib_native_ad_with_interface_builder_example]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/native_ad_with_interface_builder_example.png
[native_ad_xib_example]: https://s3.amazonaws.com/mobile-api/IOS/1.2/Documentation/native_ad_xib_example.png