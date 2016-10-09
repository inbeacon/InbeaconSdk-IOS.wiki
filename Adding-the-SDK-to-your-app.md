You can integrate the SDK using [_CocoaPods_](https://cocoapods.org/) or [_Carthage_](https://github.com/Carthage/Carthage) dependency managers or download the framework directly from the [_repository_](https://github.com/inbeacon/InbeaconSdk-IOS).

**_Cocoapods_** is the preferred way to integrate, as this will minimize additional steps.

### Using CocoaPods

#### Steps

Using CocoaPods, a few application settings must be configured for correct integration of the SDK:

<table>
  <tr>
    <td>What</td>
    <td>Why</td>
  </tr>
  <tr>
    <td>1. Add the inBeaconSDK to your Podfile </td>
    <td>To get the latest version of the InbeaconSdk from cocoapods
</td>
  </tr>
  <tr>
    <td>2. Add descriptions for use of Location </td>
    <td>In iOS, iBeacon functionality makes your app location-aware. For this reason the app needs two descriptions that are shown in the permission alerts for use of Location. </td>
  </tr>
  <tr>
    <td>3. Full background mode for location updates (optional)</td>
    <td>If you choose to run your app in full background mode  you need to enable / add this setting. </td>
  </tr>
  <tr>
    <td>4. Embedded code contains Swift	</td>
    <td>Set this flag to Yes (only for objective-C projects)</td>
  </tr>
</table>


1. ##### Add the inbeacon SDK to your podfile

  Add this to your Podfile (xcode 8 from version 2.1 upwards. Xcode 7 up to version 2.0.x)
  ```ruby
  pod ‘InbeaconSdk’, '~> 2.1'
  ```
  Also make sure the "use_frameworks!" flag is supplied. A sample Podsfile:

  ```ruby
  platform :ios, '9.0'

  target 'CocoapodTest' do

         	use_frameworks!

         	pod 'InbeaconSdk', '~> 2.1'

  end
  ```
  After this run ‘pod install’ and you’re good to go.

1. ##### Add descriptions for use of Location

  Add two text items to the custom target info.

  >Note
  >Without these, the app never asks for permission to use location and inBeacon won’t function !

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_5.png)

  Add: **NSLocationAlwaysUsageDescription**   

  Text that is shown under the permission dialog when asked for "even when you are not using the app" location permission (this is the default permission needed to use the inBeacon SDK)

  Optionally add: **NSLocationWhenInUseUsageDescription**  

  Text that is shown under the permission dialog when asked for "while using the app in the foreground". This is only necessary when using the 2-step “Selective Location Authorisation” mode.

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_6.png)

1. ##### Full background mode for location updates (*when using full-background mode only)*

  To switch the SDK into full background mode, you will need to add location update background mode to your info.plist / application settings:

  Turn background Mode on for Location updates. This allows ranging of beacon proximities in the background at any time, and removes the 3 minutes limit on ranging after entering a region.

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_7.png)

  >Note
  >Do NOT turn background mode ON when operating in Restricted-background-mode or Geofenced Location Authorisation mode.  Use this only when running the app in full-background mode for proximity ranging purposes.

1. ##### Embedded content contains swift code *(when using objective-c only)*

  The inBeacon SDK is a dynamic swift framework, and for objective-C projects, you need to set the "embedded content contains swift code" flag to ON

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_8.png)


### Using Carthage

Add the inbeacon SDK to your Cartfile with
```ruby
github "inbeacon/InbeaconSdk-IOS" ~>2.0
```
And run `carthage update`. This will update the universal InbeaconSdk-IOS framework in the Carthage checkouts directory.

### Using files from the github repository

- Universal `InbeaconSdk.framework` : everything included for working with the inBeacon API Architectures in the inBeaconSdk framework are: i386 x86_64 armv7 arm64

- `bitcoded_framwork/InbeaconSdk.framework` : stripped version with only armv7 and arm64 for use with bitcode

- Resources directory with notification sounds to be copied into your app bundle

>Note
>Two example xcode projects are provided (one in objective-C and one in swift) in the example directory.


### Steps

Using Carthage or downloaded files, a few application settings must be configured for correct integration of the SDK:

<table>
  <tr>
    <td>What</td>
    <td>Why</td>
  </tr>
  <tr>
    <td>1. add the inBeacon framework
</td>
    <td>To include the SDK. Make sure the framework is embedded, as it is a dynamic framework</td>
  </tr>
  <tr>
    <td>2. add descriptions for use of Location </td>
    <td>In iOS, iBeacon functionality makes your app location-aware. For this reason the app needs two descriptions that are shown in the permission alerts for use of Location. </td>
  </tr>
  <tr>
    <td>3. add resources to your app bundle</td>
    <td>inBeacon allows you to select customized notification sounds. These files need to be in your main application bundle (notification sounds cannot be included in a framework bundle)</td>
  </tr>
  <tr>
    <td>4. Full background mode for location updates</td>
    <td>If you choose to run your app in full background mode (recommended for full iBeacon functionality) you need to enable / add this setting. </td>
  </tr>
  <tr>
    <td>5. Embedded code contains Swift	</td>
    <td>Set this flag to Yes (only for objective-C projects)</td>
  </tr>
</table>



1. ##### Add the framework to your project

  Drag the framework to your project and make sure the framework is embedded, as it is a dynamic framework. Dragging it from your project list to the "embedded binaries" chapter is sufficient as this automatically adds it to the linked-framework-and-libraries chapter

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_9.png)

1. ##### Add descriptions for use of Location

  Add two text items to the custom target info.
  >Note
  >Without these, the app never asks for permission to use location and inBeacon won’t function!

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_10.png)

  Add: **NSLocationAlwaysUsageDescription**   

  Text that is shown under the permission dialog when asked for "even when you are not using the app" location permission (this is the default permission needed to use the inBeacon SDK)

  Optional:**NSLocationWhenInUseUsageDescription**  

  Text that is shown under the permission dialog when asked for "while using the app in the foreground". This is only necessary when using the 2-step “Selective Location Authorisation” mode.

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_11.png)

1. Bundle resources for customized notification sounds

  Customized sounds are available for local notifications. In order to use customized notification sounds, copy all files in the *./resources* directory of the SDK to your application bundle. You could do this by drag/dropping these into your "copy bundle resources" section of the Build Phases of your app:

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_12.png)

  Customized sounds can be selected in the campaign action of the inBeacon backend console.

1. Full background mode for location updates (*when using full-background mode only)*

  To switch the SDK into full background mode, you will need to add location update background mode to your info.plist / application settings:

  Turn background Mode on for Location updates. This allows ranging of beacon proximities in the background at any time, and removes the 3 minutes limit on ranging after entering a region.

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_13.png)

  >Note
  >Do NOT turn background mode ON when operating in Restricted-background-mode or Geofenced Location Authorisation mode.  Use this only when running the app in full-background mode for proximity ranging purposes.


1. Embedded content contains swift code

  The inBeacon SDK is a dynamic swift framework, and for objective-C projects, you need to set the "embedded content contains swift code" flag to ON

  ![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_14.png)


