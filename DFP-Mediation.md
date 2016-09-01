#1. Integration to DFP

In order to integrate the InLocoMedia SDK to DFP Mediation in your project you can either use CocoaPods or add the static libraries and header manually as follows:

##1a. CocoaPods
 
> CocoaPods manages library dependencies for your Xcode projects and is the recommended approach for deploying the InLocoMedia iOS SDK. If you do not know about it, check the [installation guide][cocoapods].

```cocoapods
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '7.0'

pod 'InLocoMedia-iOS-DFP-Mediation','~> 2.1.1'

```
OBS: This method automatically include our SDK as dependency to your project.

##1b. Manually
###1b.1. Integrate InLocoMedia SDK

Follow the 4 steps in the [Getting Started] (Getting-Started) to integrate the InLocoMedia SDK to your application.

##1b.2 Integrate InLocoMedia Adapters

The InLocoMedia-Adapters is a library that contains the adapters of the InLocoMedia for the main Ad Mediation Platforms. 

The integration is simple:

 1. Download the latest [**InLocoMedia Adapters Library**] [inlocomedia-adapters];
 2. Add the headers and library file (.a) to your project

![library_files]
![add_admob_library_files]

#2. Configuring the DFP

Select the intended ad type to follow the integration:
- [**Fixed-Size Banner**](DFP-Fixed-Size-Banner)
- [**Smart Banner**](DFP-Smart-Banner)
- [**Interstitial**](DFP-Interstitial)

Compatibility
===
If you are having trouble, verify if you are using the correct mediation version for the current SDK you are using


|     Mediation Version     |       SDK Version       |
|---------------------------|-------------------------|
|       [2.1.1]             |           2.+	      |
|       [2.0.2]             |           2.+	      |
|       [1.2]               |           1.6.+         |
|       [1.1]               |        1.5.0~1.5.2      |

[add_interstitial_custom_event]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_mediation_add-interstitial-custom-event.png
[library_files]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/add_library_files_1.png
[add_admob_library_files]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/admob_add_library_files_2.png

[2.1.1]: https://s3.amazonaws.com/mobile-api/IOS/v2/Release+Files/2.1/2.1.1/InLocoMediaAdMobAdapters-2.1.1.zip
[2.0.2]: https://s3.amazonaws.com/mobile-api/IOS/v2/Release+Files/2.0/2.0.2/InLocoMediaAdMobAdapters-2.0.2.zip
[1.1]: https://s3.amazonaws.com/mobile-api/IOS/1.5/Release+Files/1.5.0/libInLocoMediaAdMobAdapters-1.1.0.zip
[1.2]: https://s3.amazonaws.com/mobile-api/IOS/1.6/Adapters/InLocoMediaAdMobAdapters-1.2.0.zip
[inlocomedia-adapters]: https://s3.amazonaws.com/mobile-api/IOS/v2/Release+Files/2.1/2.1.1/InLocoMediaAdMobAdapters-2.1.1.zip
[cocoapods]: http://guides.cocoapods.org/using/getting-started.html