Integration to AdMob
===
Follow the next instructions to integrate the InLocoMedia to AdMob Mediation in your project:

1. Integration
---
Follow the 4 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [inlocomedia-adapters];
 2. Unzip the file;
 3. Add the headers and library file (.a) to your project;

![library_files]
![add_admob_library_files]

3. Add an AdMob Custom Event
---
## Banner

Add a new [custom event] [custom_event_guide] in the AdMob Web Interface with these attributes:
- Class Name: **UBEGADBannerAdapter** 
- Label: **InLocoMedia**

![add_custom_event]

## Interstitial
Add a new [custom event] [custom_event_guide] in the AdMob Web Interface with these attributes:
- Class Name: **UBEGADInterstitialAdapter** 
- Label: **InLocoMedia**

![add_interstitial_custom_event]


> If you have the following error: **Custom Event class UBEGADInterstitialAdapter does not conform to the GADCustomEventBanner protocol**, verify if you placed the correct UBEGADBannerAdapter as a Banner and UBEGADInterstitialAdapter as a Interstitial
 

Supported Formats
===
The **InLocoMediaAdapter** supports the following AdMob formats:
- Standard Banner
- Large Banner
- IAB Full-Size Banner
- IAB Leaderboard
- Smart Banner
- InterstitialAd

Compatibility
===
If you are having trouble, verify if you are using the correct mediation version for the current SDK you are using


|     Mediation Version     |       SDK Version       |
|---------------------------|-------------------------|
|       [1.2]               |           1.6.+         |
|       [1.1]               |        1.5.0~1.5.2      |

[1.1]: https://s3.amazonaws.com/mobile-api/IOS/1.5/Release+Files/1.5.0/libInLocoMediaAdMobAdapters-1.1.0.zip
[1.2]: https://s3.amazonaws.com/mobile-api/IOS/1.6/Adapters/InLocoMediaAdMobAdapters-1.2.0.zip
[inlocomedia-adapters]: https://s3.amazonaws.com/mobile-api/IOS/1.6/Release+Files/1.6.0/InLocoMediaAdMobAdapters-1.2.0.zip
[add_custom_event]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_mediation_add-banner-custom-event.png
[add_interstitial_custom_event]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_mediation_add-interstitial-custom-event.png
[library_files]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/add_library_files_1.png
[add_admob_library_files]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_add_library_files_2.png
[custom_event_guide]: https://developers.google.com/admob/android/custom-events