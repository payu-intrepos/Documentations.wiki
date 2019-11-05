------
### Welcome to the PayU-GPay wiki!

**Onboarding Requirements**

> To start transacting through Google Pay, please register yourself on Google Pay using the following [Google Onboarding](https://pay.google.com/about/business/in_console/), In this registration process please add the Merchant VPA Ids created by PayU for you. In the case of multiple VPAs, all of them need to be registered. For any queries regarding the same, drop an email to "mobile.integration@payu.in" and we will get back to you.
***

This document aims to integrate Google Pay using PayU Google Pay SDK.

### Offering

We are offering 2 types of Google Pay transactions.

* **In-App Flow:**

Where the user device has Google pay application installed. We invoke the Installed Google pay application to do the payment transaction. User will see the Bottom-sheet(_In-app_) like UI on the checkout screen.

_If the installed app doesn't support In-app, then payment will be making via _Intent flow_(Full Screen UI)._

* **Web Flow:**

If the user device doesn't have Google Pay application installed, we will show the Web UI to do the payment. It is basically a collect flow, where the Google Pay application on the other device will get the notification to do the transaction. 
NPCIs call it PULL flow: Requesting money




**Gradle:** 

`implementation 'com.payu.gpay:payu-gpay:1.1.2'`

#### Integration:  
---

##### 1. Import gradle in your project or download the [payu-gpay.aar](https://github.com/payu-intrepos/payu-gpay-mob/releases) file from github. 

##### 2. Call method checkForPaymentAvailability available in GPay to check if GPay payment is available or not on the device. This method is called before showing GPay as a checkout option.
 
**Sample**
```sh
GPay.getInstance().checkForPaymentAvailability(Activity activity, PayUGPayCallback callback, String paymentOptionHash, String merchantKey, String user_credentials)
```   
```sh
Input :
        PayUGPayCallback : the class to provide callbacks
        Activity : Activity
        paymentOptionHash : Payment Related Details hash
        merchantKey : PayU Merchant Key 
        user_credentials : Provide user credentials or use "default"
```
Notes:
```sh
 To generate paymentoptionHash use below method
                   sha512(key|command|var1|salt) 
 where key     = Provide your merchant key here
       command = "payment_related_details_for_mobile_sdk"
       var1    = Provide user credentials or use "default"
       salt    = Provide your merchant salt here
```
##### 3. Method makePayment()
	
 After successful initialisation of GPay by calling checkForPaymentAvailability method call makePayment method 
 to make payment.

**Sample**
```sh
GPay.getInstance().makePayment(Activity activity, String postData, final PayUGPayCallback payUGPayCallback, String merchantKey, View loadingDialogView);
```

```sh 
Input:
        PayUGPayCallback : the class to provide callbacks
    	Activity : activity instance
        postData : PayU postdata
        merchantKey : Your Merchant Key
        loadingDialogView : ProgressDialog View
```

```sh
Sample post data:

txnid=1524122818080&productinfo=product_info&user_credentials=default&key=*****&surl=**SUCCESS_URL**&furl=**FAILURE_URL&firstname=firstname&email=test@gmail.com&amount=10&udf1=udf1&udf2=udf2&udf3=udf3&udf4=udf4&udf5=udf5&pg=UPI&bankcode=TEZ&hash=***PAYMENT_HASH***

```
Notes:
```sh
 To generate paymentHash use below method
   sha512(key|txnid|amount|productinfo|firstname|email|udf1|udf2|udf3|udf4|udf5||||||salt)
 where key         = Provide merchant key
       txnid       = Provide transaction id
       amount      = Provide transaction amount
       productinfo = Provide product info
       firstname   = Provide customer firstname
       email       = Provide customer email
       udf1-udf5   = Used Defined values
       salt        = Provide merchant Salt
```
##### 4. PayUGPayCallback
List of the callback function provided by PayU GPay:

1.  *onPaymentFailure (String payuResponse, String merchantResponse)* - Calls when payment fails

2. *onPaymentSuccess (String payuResponse, String merchantResponse)* - Calls when payment succeeds

3. *onPaymentOptionInitialisationFailure (int errorCode,String description)* - 
    Called for GPay initialisation failure where,
    - errorCode        :     Error Code
    - description      :     Error Description

 Following are error messages w.r.t. GPay initialization failure
 
    - ErrorCode        : Description 

    - 1                : GPay payment not enabled on this merchant key     // Merchant is not registered for 
                                                                             GPay with PayU 




4. *onPaymentInitialisationSuccess()* - 
	Callback when GPay is successfully initialized.

5. *onGpayErrorReceived(int errorCode, String description)* - 
        Callback when found any error while making payment transaction.

   Following are error messages w.r.t. GPay Payment failure
 ```sh
    - ErrorCode        : Description 

    - 2                : Please check input data.     // Input Data is missing to make payment with GPay
```
---

#### 5. Sample Code
```sh
// Callback for GPay 
 PayUGPayCallback payUGPayCallback = new PayUGPayCallback() {
                @Override
                public void onPaymentFailure(String payuResponse, String merchantResponse) {
                   //Called when Payment Fails
                }

                @Override
                public void onPaymentInitialisationSuccess() {
                    super.onPaymentOptionInitialisationSuccess();
                   // Merchants are advised to show GPay option on their UI after this callback is called.
                }

                @Override
                public void onPaymentSuccess(String payuResponse, String merchantResponse) {
                                    //Called when Payment Succeeded

                }

                @Override
                public void onPaymentInitialisationFailure (int errorCode, String description) {
                  //Callback thrown in case GPay initialisation fails.
                }
                @Override
                public void onGpayErrorReceived(int errorCode, String description) {

                }
            };

```

