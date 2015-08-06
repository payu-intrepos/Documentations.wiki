#Overview
This document describes the steps for technical integration process between merchant's app and PayU SDK for enabling online transactions.

#PayU Payment Gateway
PayU offers electronic payment services to merchant mobile clients/websites through its partnerships with various banks and payment instrument companies. Through PayU, the customers would be able to make electronic payments through a variety of modes which are mentioned below:

* Credit cards
* Debit cards
* Online net banking accounts
* EMI payments
* Cash Cards
* Email Invoicing (Not useful in mobile client)
* IVR (Not useful in mobile client)
* Cash on Delivery (Not useful in mobile client) 

Screenshots of PayU mobile solutions:
* [Android Custom Browser](https://drive.google.com/ahttps://github.com/payu-intrepos/Documentations/wiki/Mobile-Integration/_edit#/payu.in/folderview?id=0B4URmsDLhGXmfjFmbDQ5b2V0bVhjdTZMNExMVHRFMG1PRFFYeUV0LU9nSWU4U0pqaW00OU0&usp=drive_web&ddrp=1#)
* [iOS SDK Downtime](https://drive.google.com/a/payu.in/folderview?id=0B4URmsDLhGXmfmN1bFFIMWxCNHdPR3I3dDNzZDY4WnJLdUIySDRqUi05eENvRS1ZeXZzUWs&usp=drive_web&ddrp=1#)
* [iOS Custom Browser](https://drive.google.com/a/payu.in/folderview?id=0B4URmsDLhGXmflVTdER3Q2NBTENJdS1KTTVlS0JaOFVvdmR0OHdna0VVZW94RzVTWElGRVk&usp=drive_web&ddrp=1#)

PayU also offers an online interface (known as _PayU Dashboard_) where the merchant has access to various features like viewing all the transaction details, settlement reports, analytical reports etc. Through this interface, the merchant can also execute actions like capturing, cancelling and refunding the transactions. This online interface can be accessed through https://www.payu.in by using the username and password provided to you.

##Payment Process Flow (For websites)
The following diagram explains how the customer makes the payment and how the process flows:
![](https://developer.payu.in/img/howpaymentworks5.png) 