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




    1.  **Create Payment Params**: `PayUModelPaymentParams` model object is provided by the SDK which you should use to provide data related to your transaction.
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
    2. **Create payment hashes**: This is the most critical part of the integration. Most of the PayU APIs need a hash for authentication purpose. You need to send a SHA512 of the payment parameters that we created in the first step. You calculate the hash on your server using the secret key (salt) provided to you by PayU. 

       Below is the sample format of post data to be sent to your server for calculating hashes

    ```
    key=0MQaQP&email=email@example.com&amount=1&firstname=John&txnid=FjKI5W&user_credentials=0MQaQP:vipin.aggarwal&udf1=&udf2=&udf3=&udf4=&udf5=&productinfo=iPhoneXS
    ```

    Note: For a minimum integration using PayU SDK, you need a payment hash and a hash for fetching available payment options. Hashes are strings that you need to set in a model object of type `PayUModelHashes`.Detailed changes required at server end can be found [here](https://github.com/payu-intrepos/Documentations/wiki/Server-Side). For sample implementation at app side, please refer `generateHashFromServer` method from the [sample app](https://github.com/payu-intrepos/iOS-SDK-Sample-App/blob/master/Swift_SampleApp/SwiftSampleApp/PayU_SDK/SDKUI/Networking/PUSAHelperClass.m).

    3. **Assign hashes in model**: Once you have received the hashes, assign relevant hashes to `PayUmodelHashes` object like below:
    ```
    let payUHashes = PayUModelHashes()
    payUHashes.paymentHash = JsonResponseFromYourServer["payment_hash"]
    payUHashes.paymentRelatedDetailsHash = JsonResponseFromYourServer["payment_related_details_for_mobile_sdk_hash"]

    ```

    Once you have created and filled an object `payUHashes` of type `PayUmodelHashes`, assign it in payment parameters.

    `paymentParams.hashes = hashes  `

    4.  **Fetch available payment options and present Checkout UI**: To populate checkout with payment options, you need to know the currently available payment options for the user. You get these options from API `getPayUPaymentRelatedDetailForMobileSDK`. Use 'PayUWebServiceResponse' class to fetch available payment options.

    ```
    weak var weakSelf = self
    let webserviceResposne = PayUWebServiceResponse()
        webserviceResposne.getPayUPaymentRelatedDetail(forMobileSDK: paymentParams) { (paymentRelatedDetails, errorMessage, extraParam) in
            if let wself = weakSelf {
                if let error = errorMessage {
                    print("Error occured in fetching payment related details: \(error)")
                    return
                } else {

                    // Show PayU's checkout UI
                    let checkoutStoryBoard = UIStoryboard.init(name: wself.checkoutStoryboardID, bundle: nil)
                    let checkoutInitialVC = checkoutStoryBoard.instantiateViewController(withIdentifier: VC_IDENTIFIER_PAYMENT_OPTION) as! PUUIPaymentOptionVC
                    checkoutInitialVC.paymentParam = wself.paymentParams
                    if let spCount = wself.surepayCount.text {
                        checkoutInitialVC.surePayCount = Int(spCount)!
                    }
                    checkoutInitialVC.paymentRelatedDetail = paymentRelatedDetails
                    wself.navigationController?.pushViewController(checkoutInitialVC, animated: true)
                }
            }
        }
    ```