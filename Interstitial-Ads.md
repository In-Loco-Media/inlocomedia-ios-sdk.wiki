A InterstitialAd is an advertisement that will fill the screen with it's content. It will appear on top of the current content and allows the user to close it.
> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

### Quick usage:

```objective-c 
#import <UbeeAPI/Ubee.h>

@interface ViewController () <UBEInterstitialAdDelegate> 
@end

@implementation ViewController

- (void)viewDidLoad
{
    UBEInterstitialAd *ad = [[UBEInterstitialAd alloc] init];
    [ad setDelegate:self];
    [ad loadAd];
}

- (void)ubeInterstitialAdDidReceiveAd:(UBEInterstitialAd *)interstitialAd
{
    //Called when the view has received an advertisement and is ready to be shown
    //You can call the interstitialAd present metodo here, or save it for any other moment you wish to present it.
    [interstitialAd presentFromViewController:self];
}

- (void)ubeInterstitialAd:(UBEInterstitialAd *)adView didFailToReceiveAdWithError:(UBEError *)error
{
    //Called when the ad request has failed.
}

- (void)ubeInterstitialAdWillAppear:(UBEInterstitialAd *)interstitialAd
{
    //Called right before the interstitialAd be shown on the screen
}

- (void)ubeInterstitialAdWillDisappear:(UBEInterstitialAd *)interstitialAd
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
UBEInterstitialAd interstitialAd = [...];

//Sets the AdView request timeout. This timeout is only for searching if there is Ads Available.
[interstitialAd setRefreshInterval:kUBEAdRequestTimeout] //Default 15 seconds.

[...]
```


> Warning: You can't call neither *presentFromViewController:* nor *loadAd* twice. 
 
> After beeing shown, the same interstitial can't be presented again. You must create another *UBEInterstitialAd* object.