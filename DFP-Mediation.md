Integration to DFP
===
Follow the next instructions to integrate the InLocoMedia to DFP Mediation in your project:

1. Integrate InLocoMedia SDK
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

3. Configuring the DFP
---
To enable mediation of InLocoMedia, you must access the [DFP interface web][dfp_site] and follow the instructions according of the ad type:
- [**Fixed-Size Banner**](DFP-Fixed-Size-Banner)
- [**Smart Banner**](DFP-SmartBanner)
- [**Interstitial**](DFP-Interstitial)

[inlocomedia-adapters]: https://s3.amazonaws.com/mobile-api/IOS/Latest/InLocoMediaAdMobAdapters.zip
[add_interstitial_custom_event]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_mediation_add-interstitial-custom-event.png
[library_files]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/add_library_files_1.png
[add_admob_library_files]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_add_library_files_2.png
[dfp_site]: http://www.google.com/dfp