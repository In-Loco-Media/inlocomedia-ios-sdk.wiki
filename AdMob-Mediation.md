Integration to AdMob
===
Follow the next instructions to integrate the InLocoMedia to AdMob Mediation in your project:

1. Integration
---
Follow the 5 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

2. Integrate InLocoMedia Adapters
---
The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [inlocomedia-adapters];
 2. Add the headers and library file (.a) to your project

![library_files]
![add_admob_library_files]

3. Add an AdMob Custom Event
---
- Click [here] [custom_event_guide] for the steps to create the custom event

## Banner

Add a new custom event in the AdMob Web Interface with these attributes:
- Class Name: **UBEGADBannerAdapter** 
- Label: **InLocoMedia**

![add_custom_event]

## Interstitial
Add a new custom event in the AdMob Web Interface with these attributes:
- Class Name: **UBEGADInterstitialAdapter** 
- Label: **InLocoMedia**

![add_interstitial_custom_event]

Supported Formats
===
The **InLocoMediaAdapter** supports the following AdMob formats:
- Standard Banner
- Large Banner
- IAB Full-Size Banner
- IAB Leaderboard
- Smart Banner
- InterstitialAd

[inlocomedia-adapters]: https://s3.amazonaws.com/mobile-api/IOS/Latest/InLocoMediaAdMobAdapters.zip
[add_custom_event]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_mediation_add-banner-custom-event.png
[add_interstitial_custom_event]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_mediation_add-interstitial-custom-event.png
[library_files]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/add_library_files_1.png
[add_admob_library_files]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_add_library_files_2.png
[custom_event_guide]: https://support.google.com/admob/v2/answer/3083407