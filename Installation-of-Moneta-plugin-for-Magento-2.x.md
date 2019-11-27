# Introduction
This manual is for the installation, configuration and the use of the payment module for Magento 2.x and
Moneta Payments. Before installing ensure sure you have the required details for setup.

You will need:
* Moneta Payments Merchant ID
* Moneta Payments password
* Moneta Payments payment plugin
* Login details to your server
* Magento administrator login details
* We also recommend before getting started you take a full backup of your website.

System requirements:
* Magento version 2.x

# Installation
1.	Download the extension.
2.	Upload the “app” folder to the root directory of your store using FTP/SSH.
3.	Enable the extension and clear the static view files.
bin/magento module:enable Moneta_Payment --clear-static-content
4.	Register the extension and initiate the database migrations.
bin/magento setup:upgrade
5.	Recompile the Magento project.
bin/magento setup:di:compile
6.	Clear the Magento store’s cache.
bin/magento cache:flush

# Configuration
1. Next go to STORES > Configuration > Sales > Payment Methods.
![image](https://user-images.githubusercontent.com/20408449/69419073-bb87cb80-0d13-11ea-8100-7a85c3330c95.png)
2. Scroll to Moneta settings and you will see the following form fields which must be populated. Please enter them here and click save. It is now installed, and you can begin testing.

![image](https://user-images.githubusercontent.com/20408449/69419235-f8ec5900-0d13-11ea-9c7c-9c8fee8cc964.png)

3. Once finished click save config. We also recommend at this point you clear the Magento cache.
4. When you receive an order you can check if payment was collected by going to sales => orders => View. You should also check to see the transaction in the Moneta back office.

# Clearing Magento cache
1. Go to System > Cache Management

![image](https://user-images.githubusercontent.com/20408449/69419575-a3647c00-0d14-11ea-91ad-0533073e43a7.png)

2. Select all blocks by pressing Select All button and press Submit button

![image](https://user-images.githubusercontent.com/20408449/69419663-cd1da300-0d14-11ea-89aa-c7fa8edc5e07.png)

# Captures
For authorized transactions you can create capture directly to IPG back office from Magento. To do this open an order and click on Invoice button at the top right side. 

![image](https://user-images.githubusercontent.com/20408449/69419748-01915f00-0d15-11ea-9a9e-f6c76ba1871c.png)

Once on the Invoice page, scroll down to the bottom, choose Capture Online dropdown menu and click on Submit Invoice button.

![image](https://user-images.githubusercontent.com/20408449/69419808-2c7bb300-0d15-11ea-8803-bd99109f1e31.png)

# Void
For authorized transactions you can void directly to IPG back office from Magento. To do this open an order and click on Void or Cancel button at the top right side. 

![image](https://user-images.githubusercontent.com/20408449/69419930-80869780-0d15-11ea-87a5-62f4492155d2.png)

# Refunds
For paid transactions you can create refunds and send them automatically to Moneta back office from Magento. To do this open the invoice of the captured order.

![image](https://user-images.githubusercontent.com/20408449/69420040-c0e61580-0d15-11ea-90bb-7be2b1fea064.png)

Then click on Credit Memo on the TOP RIGHT side menu.

![image](https://user-images.githubusercontent.com/20408449/69420100-ec690000-0d15-11ea-989e-bee362db6f5f.png)

Once on the credit memo screen click refund and you should get a message telling you the refund was successful, please verify this later in the back office.

![image](https://user-images.githubusercontent.com/20408449/69420202-21755280-0d16-11ea-89b7-acf81298ac5b.png)

## Security
Do I need to use SSL/TLS on my payment pages?

Yes, for a couple of reasons:

* It's more secure. In particular, it significantly reduces your risk of being exposed to a man-in-the-middle attack.
* Users correctly feel more comfortable sharing their payment information on pages visibly served over HTTPS. Your conversion rate is likely to be higher if your pages are served over SSL/TLS, too.

What if I don't want to set up SSL/TLS yet?
* You can test your page--but not live transactions--before installing your SSL/TLS certificate. You don't need to enable HTTPS until you're ready to go live.
* To test live transactions without your own SSL/TLS certificate, you could host your site with a provider that provides a secure subdomain.


