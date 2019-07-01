# iOS - Non - Seamless Integration

#### Non-Seamless integration helps you to use PayU's pre-built UI screens for collecting payment information from the user. It is the fastest and easiest way of integration. 

### Integration Steps
#### Copy PayU SDK files to your project
* Download the zip file from here: https://github.com/payu-intrepos/iOS-SDK-Sample-App
* Extract the contents of the zip file, and navigate to Swift_SampleApp/SwiftSampleApp
[Image]
* Drag and drop the PayU_SDK folder into your project. Make sure to check `copy content` flag
[Image]

#### Linking PayU SDKs to your project

* If importing inside a Swift project - Copy the import statements of the bridging header file of sample app to your bridging header file.


```
#import "PayU_iOS_CoreSDK.h"
#import "PUUIPaymentOptionVC.h"
#import "PUUIConstants.h"
```

* If using Obj-C, use below statements to import SDK-UI to your final View Controller. SDK-UI will take control from here. 

`#import "PUUIPaymentOptionVC.h"`
