---
## **[Custom Browser v6.0](#head1234)**
---
## **[Custom Browser v5.3](/payu-intrepos/Documentations/wiki/Customer-Browser-5.3.7-or-below)**
---
### <a name="head1234"></a>Custom browser 6.0

### Basic Code snippet to add Custom browser
    
    PayUCustomBrowserCallback payUCustomBrowserCallback = new PayUCustomBrowserCallback() {
     @Override
        public void setCBProperties(WebView webview, Bank payUCustomBrowser) 
        {
          webview.postUrl(url, payuConfig.getData().getBytes());
        }
    };
```sh
CustomBrowserConfig customBrowserConfig = new CustomBrowserConfig(merchantKey,txnId);
new CustomBrowser().addCustomBrowser(PaymentsActivity.this,customBrowserConfig , payUCustomBrowserCallback);
```


**Method addCustomBrowser()**
	
Static function in CustomBrowser class. Add Custom Browser to the application
```sh 
Input:
    	Activity : activity instance
        CustomBrowserConfig : configuration object of the custom browser
        PayUCustomBrowserCallback : this class provide callbacks 
```

**Sample**
```sh
CustomBrowser.addCustomBrowser( Activity activity, CustomBrowserConfig cbCustomBrowserConfig, PayUCustomBrowserCallback cbPayUCustomBrowserCallback)
```

### CustomBrowserConfig

Initialize CustomBrowserConfig 
CustomBrowserConfig customBrowserConfig = new CustomBrowserConfig(String merchantKey,String txnId);

**ViewPortEnable** - setViewPortWideEnable(viewPortWide)

* set **ViewPortWideEnable** true for net banking else false
    - *true* - set viewport true
    - *false* - set viewport false
    - *default* - false
	

* NOTE: set viewport true only for net banking.
	

* **AutoApprove** - setAutoApprove(boolean isAutoApprove);
    - *true* - OTP will be fetched automatically
    - *false* - OTP needs to be entered manually
    - *default* - false


* **AutoSelectOTP** - setAutoSelectOTP(boolean isAutoSelect)
    - *true* - OTP option will be selected automatically
    - *false* - User will select from either passoword or OTP
    - *default* - false


* **Back Button** - setDisableBackButtonDialog(false)
    - *false* - Back Button will be disabled
    - *true* - Back button will be shown

If using PayU SDK, you may use below mentioned code snippet:
```sh
PayUSdkDetails payUSdkDetails = new PayUSdkDetails();
customBrowserConfig.setSdkVersionName(payUSdkDetails.getSdkVersionName());
```

* **StoreOneClickHash** - setStoreOneClickHash(int storeOneClickHash)
    - *CustomBrowserConfig.STOREONECLICKHASH_MODE_NONE* - will not return one click params in response
    - *CustomBrowserConfig.STOREONECLICKHASH_MODE_SERVER* - will return one click params in response
    - *default* - none


* **Magic Retry** - setmagicRetry(boolean showMagicRetry)
    - *true* - to enable magic retry 
    - *false* - disable magic retry
    - *default* - true
	

* **Merchant SMS permission**  -	**For android M only** - customBrowserConfig.setMerchantSMSPermission(false);
    - *true* - shows dialog for permission
    - *false* - no dialog is shown to the user
    - *default* - false
	
### PayUCustomBrowserCallback
List of the callback function provided by PayU Custom Browser:

1.  *onPaymentFailure(String payuResult,String merchantResponse)* - Calls when payment fails

2. *onPaymentSuccess(String payuResult,String merchantResponse)* - Calls when payment succeeds

3. *onCBErrorReceived(int code,String errormsg)* - 
    Called for error on custom browser where,
    - code        :     Error Code
    - error msg   :  Error message


4. *setCBProperties(WebView webview, Bank payUCustomBrowser){};* - 
	Callback where webview setting is done

```sh
@Override
  public void setCBProperties(WebView webview, Bank payUCustomBrowser) {
    webview.setWebChromeClient(new PayUWebChromeClient(payUCustomBrowser));
    webview.setWebViewClient(new PayUWebViewClient(payUCustomBrowser,merchantKey));
    webview.postUrl(url, payuConfig.getData().getBytes());
}	
```

5. *onBackButton(AlertDialog.Builder alertDialogBuilder){};* - 
	This callback provides alert dialog access, so customization can be done to alert dialog.

6. *onBackApprove(){}* - 
	Calls when ‘ok’ is selected from alert dialog.

7. *onBackDismiss(){}* - 
	Calls when ‘cancel’ is selected from alert dialog

8. *public void initializeMagicRetry(Bank payUCustomBrowser,WebView webview,MagicRetryFragment magicRetryFragment)* - 
Use this method when using magic retry. 

9. *public void onPaymentTerminate()* - Called when payment is terminated        

---

### Sample Code
```sh
// Callback for CB 
 PayUCustomBrowserCallback payUCustomBrowserCallback = new PayUCustomBrowserCallback() {
                @Override
                public void onPaymentFailure(String payuResponse,String merchantResponse) {
                    Intent intent = new Intent();
                    intent.putExtra(getString(R.string.cb_result), merchantResponse);
                    intent.putExtra(getString(R.string.cb_payu_response), payuResponse);
                    if(storeOneClickHash == PayuConstants.STORE_ONE_CLICK_HASH_SERVER && null != merchantHash){
                        intent.putExtra(PayuConstants.MERCHANT_HASH, merchantHash);
                    }
                    setResult(Activity.RESULT_CANCELED, intent);
                    finish();
                }

                @Override
                public void onPaymentTerminate() {
                }

                @Override
                public void onPaymentSuccess(String payuResponse,String merchantResponse) {
                    Intent intent = new Intent();
                    intent.putExtra(getString(R.string.cb_result), merchantResponse);
                    intent.putExtra(getString(R.string.cb_payu_response), payuResponse);
                    if(storeOneClickHash == PayuConstants.STORE_ONE_CLICK_HASH_SERVER && null != merchantHash){
                        intent.putExtra(PayuConstants.MERCHANT_HASH, merchantHash);
                    }
                    setResult(Activity.RESULT_OK, intent);
                    finish();
                }

                @Override
                public void onCBErrorReceived(int code, String errormsg) {
                }



                @Override
                public void setCBProperties(WebView webview, Bank payUCustomBrowser) {
                    webview.setWebChromeClient(new PayUWebChromeClient(payUCustomBrowser));
                    webview.setWebViewClient(new PayUWebViewClient(payUCustomBrowser,merchantKey));
                    webview.postUrl(url, payuConfig.getData().getBytes());
                }

                @Override
                public void onBackApprove() {
                    PaymentsActivity.this.finish();
                }

                @Override
                public void onBackDismiss() {
                    super.onBackDismiss();
                }

                @Override
                public void onBackButton(AlertDialog.Builder alertDialogBuilder) {
                    super.onBackButton(alertDialogBuilder);
                }

                @Override
                public void initializeMagicRetry(Bank payUCustomBrowser,WebView webview,MagicRetryFragment magicRetryFragment){
                    webview.setWebViewClient(new PayUWebViewClient(payUCustomBrowser, magicRetryFragment,merchantKey));
                    Map<String, String> urlList = new HashMap<String, String>();
                    urlList.put(url, payuConfig.getData());
                    payUCustomBrowser.setMagicRetry(urlList);
                }

            };

            // Set configuration for CB
            CustomBrowserConfig customBrowserConfig = new CustomBrowserConfig(merchantKey,txnId);
            customBrowserConfig.setViewPortWideEnable(viewPortWide);
            customBrowserConfig.setAutoApprove(true);
            customBrowserConfig.setAutoSelectOTP(true);
            customBrowserConfig.setDisableBackButtonDialog(false);
            customBrowserConfig.setStoreOneClickHash(CustomBrowserConfig.STOREONECLICKHASH_MODE_SERVER);
            customBrowserConfig.setMerchantSMSPermission(true);
            customBrowserConfig.setmagicRetry(true);

            new CustomBrowser().addCustomBrowser(PaymentsActivity.this,customBrowserConfig , payUCustomBrowserCallback);
```