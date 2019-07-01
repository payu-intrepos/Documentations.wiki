
#### Non-Seamless integration helps you to use PayU's pre-built UI screens for collecting payment information from the user. It is the fastest and easiest way of integration. 

## Integration Steps

1. **Copy PayU SDK files to your project**

    1. Download the zip file from here: https://github.com/payu-intrepos/iOS-SDK-Sample-App
    2. Extract the contents of the zip file, and navigate to Swift_SampleApp/SwiftSampleApp 
&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/payu-intrepos/Documentations/906c5acea88d0c21950e5a4f67fb903137d796cb/Folder_Hierarchy.png" alt="Folder Location" width="600" height="200">

    3. Drag and drop the PayU_SDK folder into your project. Make sure to check _copy items if needed_ flag
&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/payu-intrepos/Documentations/906c5acea88d0c21950e5a4f67fb903137d796cb/Drag_and_Drop_PayU_SDKs.png" alt="Drag and Drop" width="600" height="350">


2. **Import PayU SDKs**

* If importing inside a Swift project - Copy the import statements of the bridging header file of sample app to your bridging header file.

```
#import "PayU_iOS_CoreSDK.h"
#import "PUUIPaymentOptionVC.h"
#import "PUUIConstants.h"
```

* If using Obj-C, use below statements to import SDK-UI to your final View Controller, i.e., the last VC after which you want customers to add their payment information. SDK-UI will take control from here. 

`#import "PUUIPaymentOptionVC.h"`


3. **Consume PayU's SDKs**

    1. Create `PayUModelPaymentParams` object and set its properties as per the data in your transaction 

```
        let paymentParams = PayUModelPaymentParams()
        paymentParams.key = merchantKey.text
        paymentParams.transactionID = transactionId.text
        paymentParams.amount = amount.text
        paymentParams.firstName = "John"
        paymentParams.email = email.text
        paymentParams.phoneNumber = "9999900000"
        paymentParams.environment = environment.text
        paymentParams.udf1 = ""
        paymentParams.udf2 = ""
        paymentParams.udf3 = ""
        paymentParams.udf4 = ""
        paymentParams.udf5 = ""
        paymentParams.userCredentials = userCredential.text
        paymentParams.surl = "https://payu.herokuapp.com/ios_success"
        paymentParams.furl = "https://payu.herokuapp.com/ios_failure"
        paymentParams.productInfo = "iPhoneXS" //Add information about the production for which transaction is being initiated
```

    2. Create payment hashes. This is the most critical part of the integration. Here we create SHA of the payment parameters that we created in the first step.

