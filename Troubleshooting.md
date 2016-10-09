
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
