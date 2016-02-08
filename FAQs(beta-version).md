
#####1 Qes : Is there any documentation and sample app for hybrid application or phonegap?
Ans : Sorry,we do not have any documentation and plugin for Hybrid Application or Phonegap but we have the Sample App for the same.Please refer Phonegap [Sample App](https://github.com/guruchetansingh/webportalsampleapp/tree/phonegap/app)



#####2 Qes : Is there any plugin to integrate PayU SDK for PhoneGap?
Ans : Yes, PayU provide sample app for Phonegap.But there is no plugin for integrating PayU SDK in your app.If anyone wants to use PayU Payment Gateway for hybrid app, can implement PayU APIs itself.Please refer [Integration Document ver2.5 ](https://drive.google.com/a/payu.in/file/d/0B-2lbJ9wv91JWTdOODl4c25PWHM/view)
for PayU APIs.



#####3 Qes : What are the different card types used in PayU SDK?
Ans : Below are Debit Cards:

<Table>
	<th>Card Type</th>
	<th>Bank Code</th>

	<tr>
		<td>Visa Cards</td>
		<td>VISA</td>
	</tr>

	<tr>
		<td>MasterCard</td>
		<td>MAST</td>
	</tr>

	<tr>
		<td>SBI Maestro</td>
		<td>SMAE</td>
	</tr>

	<tr>
		<td>Other Maestro</td>
		<td>MAES</td>
	</tr>
	
</Table>


Below are Credit Cards:

<Table>
	<th>Card Type</th>
	<th>Bank Code</th>

	<tr>
		<td>Visa/Master</td>
		<td>CC</td>
	</tr>

	<tr>
		<td>AMEX Cardsr</td>
		<td>AMEX</td>
	</tr>

	<tr>
		<td>Diners</td>
		<td>DINR</td>
	</tr>

</Table>

#####4 Qes : What are Progaurd rules for SDK or Custom Browser?
Ans : Following are progaurd rules :

    -keep class com.payu.sdk.** {
    *;
    }

    -keepattributes InnerClasses, Exceptions

    -keepclassmembers class * {
    @android.webkit.JavascriptInterface <methods>;
    }

    -keepclassmembers class com.payu.custombrowser.** {
    *;
    }

    -keepattributes Signature

    -keep class com.payu.sdk.ProcessPaymentFragment {
     protected void startPaymentProcessActivity(com.payu.sdk.PayU.PaymentMode, com.payu.sdk.Params);
    }

    -keepattributes *Annotation*
    -keepattributes JavascriptInterface
    -keep public class com.payu.sdk.ProcessPaymentActivity$PayUJavaScriptInterface
    -keep public class * implements com.payu.sdk.ProcessPaymentActivity    $PayUJavaScriptInterface
    -keepclassmembers class com.payu.sdk.ProcessPaymentActivity$PayUJavaScriptInterface {
       <methods>;
    }




#####5 Qes : How to switch environment from testing to production in PayU SDK?
Ans : Please refer sample app.Please change value of env variable accordingly for testing or production, in MainActivity in sample app. 

Please refer following code :

    int env = PayuConstants.PRODUCTION_ENV; //for production
    int env = PayuConstants.STAGING_ENV; //for testing




#####6 Qes : How to integrate PayU Money Wallet as separate checkout?
Ans : Please refer below code in PayUBaseActivity in sdkui module in sample app :

    else if(id == R.id.button_payumoney){
       launchPayumoney();




#####7 Qes : What are mandatory parameters for making payment?
Ans : Please refer page no. 8 in [Integration Document ver2.5 ](https://drive.google.com/a/payu.in/file/d/0B-2lbJ9wv91JWTdOODl4c25PWHM/view)



#####8 Qes : Is there any class in SDK for card validation?
Ans : SDK is having a class named PayuUtils. Followings are its few methods 

    //to validate card number,it also take care of length validation, luan validation
    Boolean validateCardNumber(String cardNumber) 


    //returns the issuer type e.g., VISA, MAST, 
    String getIssuer(String mCardNumber) 


    // takes care of card number validation using luan algorithms, does not perform length validation
    Boolean luhn(String cardNumber)



    // takes care of cvv validation, e.g., AMEX -> 4 digit, SMAE -> no cvv, others -> 3 digits
    validateCvv(String cardNumber, String cvv)



    // to validate expiry date 
    boolean validateExpiry(int expiryMonth, int expiryYear)

To use these methods you need object of PayuUtils class.

For Example:

    PayuUtils payuUtils = new PayuUtils();
    issuer = payuUtils.getIssuer(charSequence.toString());




#####9 Qes : Does merchant need PCI/DSS certificate?
Ans : When merchant collects the customer card details on their own website/server and post them to PayU.The merchant must be PCI-DSS certified in this case. For further information on PCI-DSS certification please contact your Account Manager at PayU.



#####10 Qes : Why do we need so many hashes?
Ans : For security purpose, hash is mandatory.Whenever you talk to PayU server you need a hash.For every API there is a separate hash because all API are public.

**For example, verify_payment API :**

This web-service is used to reconcile the transaction with PayU. When we post back the final response to you (merchant), we provide a list of parameters (including the status of the transaction – For example, success, failed etc). On a few occasions, the transaction response is initiated from our end, but it doesn’t reach you due to network issues or user activity (like refreshing the browser etc).

This API is helpful to tackle such cases - where you can execute it to get the status of the transaction.Since you already have the txnID (Order ID generated at your end) value for such cases, you simply 
need to execute the verify_payment API with the necessary input parameters. The output would return you the transaction status and various other parameters also.Another usage of this API is to provide an additional layer of verification of the transaction (in addition to checksum). You can verify the status and other parameters received in the post response via this API.

Testing url for verify transaction :

    https://mobiletest.payu.in/merchant/postservice?form=2

Production url for verify transaction:

    https://info.payu.in/merchant/postservice.php?form=2


You need to  generate hash from your server for verify transaction, logic is as below : 

    sha512(key|command|var1|salt)
    (eg. hash = sha512(0MQaQP | verify_payment | 123455666677 |13p0PXZk))

Description of verify transaction API’s params :

    key=YOUR KEY
    command=verify_payment
    salt= YOUR SALT
    var1=YOUR TRANSACTION ID

You need to pass generated hash using above logic to post data which is being send to PayU server.


Post data you need to send to PayU server:

    key=0MQaQP&hash=e43ede14c88c70e27f47001b4207aefda114e665fe054e1eeeaa7d2c1cda41449d04dae1b63074b13d48098d404dae4b31216214a557d39265d55a45249dba2e&command=verify_payment&var1=123455666677


    key=0MQaQP(YOUR KEY)
    hash=e43ede14c88c70e27f47001b4207aefda114e665fe054e1eeeaa
     7d2c1cda41449d04dae1b63074b13d48098d404dae4b31216214a55
    7d39265d55a45249dba2e(generated using sha512(key|command|var1|salt) from your server)
    command=verify_payment
    var1=123455666677(YOUR TRANSACTION ID )

Post response via this API :

--- if Merchant transaction ID is missing

    array('status' => 0, 'msg' => 'Parameter missing')

--- if Merchant transaction ID isn't found

    array('status' => '1', 'msg' => 'Transaction Fetched Successfully', 

    'transaction_details' => array('mihpayid' => 'Not Found', 'status' => 'Not Found'));

--- if successfully fetched

    array('status' => '1',

    'msg' => 'Transaction Fetched Successfully',

    'transaction_details' =>array('mihpayid' => Transaction ID,

    );






#####11 Qes : Incorrectly calculated Hash
Ans : There can be any of below reasons for this error.

1) The hash calculation code at merchant server is not properly implemented. Please refer [Server Side Document](https://github.com/payu-intrepos/Documentations/wiki/4.-Server-Side)
for correct implementation of hash calculation.

2) Sending any other hash then Payment hash to PayU. Payment Hash must be sent along with post params to PayU for transaction.

3) Not sending exactly same number of parameters to PayU as used used while generating hash. Exactly same number of parameters that are used for hash generation must be passed to PayU for transaction.



#####12 Qes : Why does SSL error come in case of SRUL/FRUL
Ans : If SURL/FURL is not https then SSL error occurs but it happens some time not always with case of http.



#####13 Qes : How the pg success be affected by One Tab functionality ?
Ans : One tap payment is providing benefits in various ways:

* low bounce rates
* Reduced cart abandonment ratio
* Less failure points
* Reduced human intervention, thus ensuring low failure due to customer errors (typos etc)
Network errors

All these, clubbed together are going to improve the success rates of the PG considerably. The exact % will be known once it is widely used in the market, however since we observed with historical data that there are about 20-25% failure rates are due to above mentioned reasons, we are bound to reduce it.



#####14 Qes : Can merchant generate hash from PayU SDK ?
Ans : Yes, merchant can also generate hash from PayU SDK but it's not recommendable  because in this case key and salt will be hard coded so any body can use key and salt for making payment and it's not secure.



#####15 Qes : Can merchant generate hash from PayU SDK ?
Ans : Yes, merchant can also generate hash from PayU SDK but its not recommendable  because in this case key and salt will be hard coded so any body can use key and salt for making payment and its not secure.



#####16 Qes : Is there a tool to test hash generation?
Ans : Refer [Hash generation Tool](https://payuhashgeneration.herokuapp.com/). 

The merchant can check if he is calculating hash correctly by entering the same parameters in above tool and then test the hashes generated with the hashes he is getting from his code.



#####17 Qes : Why to use surl and furl ?
Ans : When the transaction is a success then the PayU posts the response to the Surl and if transaction is a Failure then PayU posts the response to the Furl provided by the merchant.



#####18 Qes : Not redirecting to Surl and Furl ?
Ans : Refer sample Surl and Furl implementations at [Server Side Document](https://github.com/payu-intrepos/Documentations/wiki/4.-Server-Side)

Surl calls the function :
    
    PayU.onSuccess(input) 
    
and Furl calls the function :

    PayU.onFailure(input)
Also refer to PaymentsActivity.java in sample app.




#####19 Qes : Not redirecting to Furl when back button is pressed from an ongoing transaction ?
Ans : When back button is pressed then below method is called in PaymentsActivity.java


    @Override
    public void onBackPressed(){
        if(cancelTransaction){
            cancelTransaction = false;
            Intent intent = new Intent();
            intent.putExtra("result", "Transaction canceled due to back pressed!");
            setResult(RESULT_CANCELED, intent);
            super.onBackPressed();
            return;
        }

        AlertDialog.Builder alertDialog = new AlertDialog.Builder(this);;
        alertDialog.setCancelable(false);
        alertDialog.setMessage("Do you really want to cancel the transaction ?");
        alertDialog.setPositiveButton("Ok", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                cancelTransaction = true;
                dialog.dismiss();
                onBackPressed();
            }
        });
        alertDialog.setNegativeButton("Cancel", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                dialog.dismiss();
            }
        });
        alertDialog.show();
    }

Thus it simply shows an Alert Dialog and if you press OK then it finishes the current activity thus does not calls the Furl. Furl is called only when the transaction status is failure , then PayU automatically send the response to the Furl.



#####20 Qes : Do I need PCI/DSS certificate?
Ans : When merchant collects the customer card details on their own website/server and post them to PayU.The merchant must be PCI-DSS certified in this case. For further information on PCI-DSS certification please contact your Account Manager at PayU.



#####21 Qes : How to bypass SSL certificate?
Ans : Pending



#####22 Qes : Does merchant’s server need to be configured as HTTPS or HTTP?
Ans : HTTPS



#####23 Qes : What is the session time-out period for the PayU gateway?That is,if I do not enter any details,confirm or cancel payment for a significant amount of time,will I get a session expired message?If yes, what is that time period and is it configurable?
Ans : PayU page will not get expire however the PayU id generated will get expired or bounced if customer does not anything after landing on the payment page after 3 hours. Also if after 3 hours if customer enters the card details, new PayUid will get generated and transaction will go through.



#####24 Qes : How to extract the payment failure reason from Android SDK?Is there any API which can provide failure reason for a particular transaction?-
Ans : There is no API which provide failure reason for a particular transaction.To see reason for transaction failure,use your merchant panel.



#####25 Qes : Need to remove the Verify API icon/button from the list of available payment options in mobile(Android)?
Ans : Look into onPaymentRelatedDetailsResponse() method in PayUBaseActivity in sdkui module

    @Override
    public void onPaymentRelatedDetailsResponse(PayuResponse payuResponse) {
     mPayuResponse = payuResponse;
        …..
        …..
    findViewById(R.id.linear_layout_verify_api).setVisibility(View.VISIBLE);
        …...
    }

Set verify button/layout visibility to GONE:
 
     findViewById(R.id.linear_layout_verify_api).setVisibility(View.GONE);



#####26 Qes : While using PayU live credentials in production mode,response is like "not allowed in production mode". 
Ans : pending

#####27 Qes : Does PayU accepts the following card types :

- Master
- Visa
- Maestro(both 19 & 16 Digit)
- Rupay
- Amex 

Ans : Yes.

#####28 Qes : What is max character length for card number?

Ans : For Maestro 19, 16 otherwise.

#####29 Qes : What is max character length for CVV?
Ans :  4 is for Amex card holders, 3 otherwise.

#####30 Qes : How does PayU handle card with more than 16 digit(eg .for 19 digit maestro card, cvv and expiry are not needed;so they should get greyed out/invisible)?

Ans : This thing is handled in Sample App, please refer [PayU Mobile Integration Kit](https://github.com/payu-intrepos/Documentations/wiki/Mobile-Releases) for Sample App.


 