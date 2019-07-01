# Client Side

To start off the integration process, you would be provided a test setup by PayU where you would be given a test merchant account and test credit card credentials to have a first-hand experience of the overall transaction flow. Here, you can make transaction request in our sample app (pointed to the testing server). Next step is to integrate the SDK code with your app. Once the testing is complete, you should be ready to point your app to the PayU production server for some real transactions.

### Test credentials
You should start with test key and salt (which targets test server) to enable extra logs. Please contact your Key account manager or drop an email to mobile.integration@payu.in along with your app name and registered email id.  

### Dummy test card
This will succeed only on _test environment_. Also all other cards (real or not) will fail on test server.  
> Name on Card: Any name  
> Card Number: 5123456789012346
> CVV: 123  
> Expiry Date: 05/2020  

***

#[Android SDK integration](https://github.com/payu-intrepos/Documentations/wiki/6.-Android-SDK-Integration)
#[Android CB integration](https://github.com/payu-intrepos/Documentations/wiki/7.-Android-Custom-Browser)
#[iOS SDK integration](https://github.com/payu-intrepos/Documentations/wiki/8.-iOS-SDK-integration)