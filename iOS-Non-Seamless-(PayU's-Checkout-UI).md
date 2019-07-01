# iOS - Non - Seamless Integration

#### Non-Seamless integration helps you to use PayU's pre-built UI screens for collecting payment information from the user. It is the fastest and easiest way of integration. 

### 1. Integration Steps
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

#### Integration

* To import our SDK just import `PayU_iOS_CoreSDK.h` file as below

        #import "PayU_iOS_CoreSDK.h"
* Get all the required parameters
* Create an object of `PayUModelPaymentParams` and set all the parameter in it
	
        @property (strong, nonatomic) PayUModelPaymentParams *paymentParamForPassing;
        self.paymentParamForPassing = [PayUModelPaymentParams new];
        self.paymentParamForPassing.key = @"0MQaQP";
        self.paymentParamForPassing.transactionID = @"Ywism0Q9XC88qvy";
	    self.paymentParamForPassing.amount = @"10.0";
	    self.paymentParamForPassing.productInfo = @"Nokia";
	    self.paymentParamForPassing.firstName = @"Ram";
	    self.paymentParamForPassing.email = @"email@testsdk1.com";
	    self.paymentParamForPassing.userCredentials = @"ra:ra";
	    self.paymentParamForPassing.phoneNumber = @"1111111111";
	    self.paymentParamForPassing.SURL = @"https://payu.herokuapp.com/ios_success";
	    self.paymentParamForPassing.FURL = @"https://payu.herokuapp.com/ios_failure";
	    self.paymentParamForPassing.udf1 = @"u1";
	    self.paymentParamForPassing.udf2 = @"u2";
	    self.paymentParamForPassing.udf3 = @"u3";
	    self.paymentParamForPassing.udf4 = @"u4";
	    self.paymentParamForPassing.udf5 = @"u5";
	    self.paymentParamForPassing.Environment = ENVIRONMENT_PRODUCTION;
	    self.paymentParamForPassing.offerKey = @"offertest@1411";

* You don't need to set udf1-5 in case you are not using them
email and firstname can be empty strings "" if you don't want to use them
For store user card feature you need to set userCredentials

        self.paymentParamForPassing.userCredentials = @"ra:ra"

* For offers you need to set `offerKey`

        self.paymentParamForPassing.offerKey = @"offertest@1411"

* For any other payment default param (like phone and others) 

        self.paymentParamForPassing.phoneNumber = @"1111111111";

* Get the required hashes by using your own server. Set the hashes as below

        self.paymentParamForPassing.hashes.paymentHash = @"ade84bf6dd9da35d0aab50a5bf61d6272ab0fc488b361b65c66745054aacf1900e3c60b5022d2114bae7360174ebcb3cd7185a5d472e5c99701e5e7e1eccec34";
        self.paymentParamForPassing.hashes.paymentRelatedDetailsHash = @"915299224c80eff0eb2407b945a5087556292f58baca25fd05a0bceb6826aa9eb531810001dd4b4677dd928dd60d39eecf843b2189f213f9bb82c5a9483e3aac";
        self.paymentParamForPassing.hashes.VASForMobileSDKHash = @"5c0314c2781876f7e0a53676b0d08e1457dafe904d2d15d948626b57409538d51093eef4f15c792b1b9651be7b5659efdd45926e43a1145d68cea094687011ca";
        self.paymentParamForPassing.hashes.deleteUserCardHash = @"03e10e892005755f91061121036fb1b10f46202b4138d182f153c5de5c7fd44930ed94b32fac230e59bac1e4ca123aca3297e4b9d25024bf13237db9721fec1a";
        self.paymentParamForPassing.hashes.offerHash = @"1e99fdb59bd91c1a85624104c0fcfae34d7fcb850dd17a0b75e7efe49857d15fdefc47dd0d86ca34cbc3a8b580839aea6341a573e4e60dc1ddcf7ecc32bf9cae";


* Environment can be set by

   ENVIRONMENT_PRODUCTION is for Production and 
   ENVIRONMENT_MOBILETEST is for MobileTest
        
	`self.paymentParamForPassing.Environment = ENVIRONMENT_PRODUCTION;`


**Note:** 

1) Make sure you are deleting CardToken and MerchantHash from your server while deleting one tap cards from PayU server.

2) After SDK setup for One Tap Payment, please refer updated CB integration doc to complete One Tap integration.