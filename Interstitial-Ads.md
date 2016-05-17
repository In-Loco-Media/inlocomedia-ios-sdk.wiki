A InterstitialAd is an advertisement that will fill the screen with it's content. It will appear on top of the current content and allows the user to close it.
> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

### Quick usage:

```objective-c 
#import <InLocoMediaAPI/InLocoMedia.h>

@interface ViewController () <ILMInterstitialAdDelegate> 
@end

@implementation ViewController

- (void)viewDidLoad
{
    ILMInterstitialAd *ad = [[ILMInterstitialAd alloc] init];
    [ad setDelegate:self];
    [ad loadAd];
}

- (void)ubeInterstitialAdDidReceiveAd:(ILMInterstitialAd *)interstitialAd
{
    //Called when the view has received an advertisement and is ready to be shown
    //You can call the interstitialAd present method here, or save it for any other moment you wish to present it.
    [interstitialAd present];
}

- (void)ubeInterstitialAd:(ILMInterstitialAd *)adView didFailToReceiveAdWithError:(ILMError *)error
{
    //Called when the ad request has failed.
}

- (void)ubeInterstitialAdWillAppear:(ILMInterstitialAd *)interstitialAd
{
    //Called right before the interstitialAd be shown on the screen
}

- (void)ubeInterstitialAdWillDisappear:(ILMInterstitialAd *)interstitialAd
{
    //Called right before the interstitialAd be dismissed from the screen
}

@end
```
Aditional Configuration Parameters
---

- **Timeout**: You can set a timeout in seconds to request the ad. (Máximum time to check if there is any ad available)
    > Default Value: 15 seconds

## Usage:

```java 
ILMInterstitialAd interstitialAd = [...];

//Sets the AdView request timeout. This timeout is only for searching if there is Ads Available.
[interstitialAd setRefreshInterval:kILMAdRequestTimeout] //Default 15 seconds.

[...]
```


> Warning: You can't call neither *presentFromViewController:* nor *loadAd* twice. 
 
> After beeing shown, the same interstitial can't be presented again. You must create another *ILMInterstitialAd* object.