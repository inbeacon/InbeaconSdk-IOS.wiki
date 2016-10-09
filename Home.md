![image alt text](https://github.com/inbeacon/InbeaconSdk-IOS/blob/master/documentation/image_0.png)

## inBeacon iOS xCode Swift and Objective-C SDK guide


This document describes the latest version of the inBeacon iOS xCode SDK

© 2016 inBeacon bv. Padualaan 8 UtrechtInc Room Z108 3584 CH Utrecht The Netherlands

## inBeacon SDK’s

Integrating inBeacon is now easier than ever. It’s a matter of pasting a few lines of code to integrate our SDK into your project. The inBeacon mobile SDK’s are available for the following platforms:

* inBeacon iOS swift and objective-c SDK		(available)
* inBeacon Android java SDK				(available)
* inBeacon Xamarin Android & iOS SDK			(available)
* inBeacon Cordova Android & iOS SDK			(available)


For other environments and platforms, the inBeacon mobile API can be addressed directly.




# Troubleshooting

<table>
  <tr>
    <td>Problem</td>
    <td>Solution</td>
  </tr>
  <tr>
    <td>Compile error
dyld: Library not loaded: @rpath/libswiftCore.dylib
Reason: image not found</td>
    <td>Set "embedded content uses swift code" flag to YES in build settings</td>
  </tr>
  <tr>
    <td>Logging
🔴🔴 SDK: ##########  ###### Error: NSLocationAlwaysUsageDescription not defined in plist
</td>
    <td>include the NSLocationAlwaysUsageDescription
Value in your plist for iBeacon interactions</td>
  </tr>
  <tr>
    <td>Runtime error
dyld: Library not loaded: @rpath/InbeaconSdk.framework/InbeaconSdk
Reason: image not found
</td>
    <td>Include the framework in the “embedded libraries” section of the General tab of the target</td>
  </tr>
  <tr>
    <td>Link error:
ld: warning: ignoring file /Users/rvw/proj/iPhoneapps/xcodeProjects/test/inbeaconSDKv2testobjc/InbeaconSdk.framework/InbeaconSdk, missing required architecture x86_64 in file /Users/rvw/proj/iPhoneapps/xcodeProjects/test/inbeaconSDKv2testobjc/InbeaconSdk.framework/InbeaconSdk (2 slices)
Undefined symbols for architecture x86_64:
  "_OBJC_CLASS_$__TtC11InbeaconSdk11InbeaconSdk", referenced from:
      objc-class-ref in AppDelegate.o
ld: symbol(s) not found for architecture x86_64
</td>
    <td>You used the iphoneOS version of the framework for a simulator environment. Use the “universal” version of the framework.

The iphoneOS version only contains the arm7 and arm64 architectures. </td>
  </tr>
  <tr>
    <td>App crash
0x100149a10 <+3120>: brk    #0x1  EXC_BREAKPOINT

</td>
    <td>Make sure there are no “invisible” characters like unicode  zero-width-space in the client-ID or client-secret.

This can be the result from copy-paste from this document.</td>
  </tr>
</table>


If you are running into problems while integrating the SDK you can always create a ticket using the help button at the bottom of the screen in the inbeacon backend (console.inbeacon.nl)

![image alt text](image_16.png)

Or email to [support@inbeacon.nl](mailto:support@inbeacon.nl)
