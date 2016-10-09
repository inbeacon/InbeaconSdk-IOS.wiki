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

