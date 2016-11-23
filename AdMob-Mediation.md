#1. Integration to AdMob

In order to integrate the InLocoMedia SDK to AdMob Mediation in your project you can either use CocoaPods or add the static libraries and header manually as follows:

##1a. CocoaPods
 
> CocoaPods manages library dependencies for your Xcode projects and is the recommended approach for deploying the InLocoMedia iOS SDK. If you do not know about it, check the [installation guide][cocoapods].

```cocoapods
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '7.0'

pod 'InLocoMedia-iOS-AdMob-Mediation','~> 2.1.1'

```
OBS: This method automatically include our SDK as dependency to your project.

##1b. Manually
###1b.1. Integration

Follow the 4 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

##1b.2. Integrate InLocoMedia Adapters

The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [inlocomedia-adapters];
 2. Unzip the file;
 3. Add the headers and library file (.a) to your project;
 
![library_files]
![add_admob_library_files]

#2. Add an AdMob Custom Event

1. **Sign in** to your [AdMob][admob] account.
2. Click the **Monetize** tab.
3. Under **All apps** on the left-hand side, select the app you want to update.
4. Click **Edit mediation** to the right of the ad unit you want to modify.
5. Click **+ New ad network**.
6. Click **+ Custom event**.
7. Fill the fields with the following attributes:
8. For Banner:
   - Class Name: **ILMGADBannerAdapter** 
   - Label: **InLocoMedia**
   - Parameter: ```{"ad_unit_id": "<your_banner_ad_unit>" } ```
   - Add your ad unit is opcional. Be careful to use the right format when adding the ad unit, you should use json style as described on the picture 


   ![add_custom_event_ios]

9. For Interstitial IOS:
   - Class Name: **ILMGADInterstitialAdapter** 
   - Label: **InLocoMedia**
   - Parameter: ```{"ad_unit_id": "<your_interstitial_ad_unit>" } ```

   ![add_interstitial_custom_event_ios]

10. Click **Continue**.
11. Allocate traffic by entering an eCPM value for the custom event. Put the recommended values for the specific AdUnit type (One for banners and other for Interstitial)

> If you have any doubts on creating the Custom Event, click [here] [custom_event_guide]
Supported Formats.

> **Remember to set the recommended values for the eCPM, otherwise you may not be able to see a InLocoMedia banner**

> If you have the following error: **Custom Event class ILMGADInterstitialAdapter does not conform to the GADCustomEventBanner protocol**, verify if you placed the correct ILMGADBannerAdapter as a Banner and ILMGADInterstitialAdapter as a Interstitial

> Remember to set the recommended values for the eCPM, otherwise you may not be able to see a InLocoMedia banner. 

> Ask us the current eCPM here: monetization@inlocomedia.com. 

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
|       [2.1.1]             |           2.+	      	  |
|		[2.0.2]		 	    |   		2.+	   		  |
|       [1.2]               |           1.6.+         |
|       [1.1]               |        1.5.0~1.5.2      |

[2.1.1]: https://s3.amazonaws.com/mobile-api/IOS/v2/Release+Files/2.1/2.1.1/InLocoMediaAdMobAdapters-2.1.1.zip
[2.0.2]: https://s3.amazonaws.com/mobile-api/IOS/v2/Release+Files/2.0/2.0.2/InLocoMediaAdMobAdapters-2.0.2.zip
[1.1]: https://s3.amazonaws.com/mobile-api/IOS/1.5/Release+Files/1.5.0/libInLocoMediaAdMobAdapters-1.1.0.zip
[1.2]: https://s3.amazonaws.com/mobile-api/IOS/1.6/Adapters/InLocoMediaAdMobAdapters-1.2.0.zip
[inlocomedia-adapters]: https://s3.amazonaws.com/mobile-api/IOS/v2/Release+Files/2.1/2.1.1/InLocoMediaAdMobAdapters-2.1.1.zip
[add_custom_event_ios]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/admob_mediation_add_banner_custom_event.png
[add_interstitial_custom_event_ios]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/admob_mediation_add_interstitial_custom_event.png
[library_files]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/add_library_files_1.png
[add_admob_library_files]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/admob_add_library_files_2.png
[custom_event_guide]: https://developers.google.com/admob/android/custom-events
[cocoapods]: http://guides.cocoapods.org/using/getting-started.html
