# Introduction
This manual is for the installation, configuration and the use of the payment module for Magento 2.x and
Moneta Payments. Before installing ensure sure you have the required details for setup.

You will need:
* Moneta Payments Merchant ID
* Moneta Payments password
* Moneta Payments payment plugin
* Login details to your server
* Magento administrator login details
* Access to SSH on your server

We also recommend before getting started you take a full backup of your website.
System requirements:
* Magento version 2.x
* PHP version 5.5+
* The Cron Job needs to be set up correctly, otherwise the module cannot be installed. Information can be found
here: http://devdocs.magento.com/guides/v2.0/config-guide/cli/config-cli-subcommands-cron.html
# Installation via SSH Only
1. Take a backup of your website first
2. Download and unzip the module (ideally to your desktop)
3. Open your file manager to view your server (ideally using a program like WinSCP) and go to the root of your Magento installation and open the app directory.
4. If it does not already exist create a new directory called "code" within the app directory.
5. Upload the directory "Net" located within /module-Net_Intelligent/module-Net_Intelligent/app/code/ from your desktop to the code directory on the server. Make sure that the
files are owned by the same linux user as your Magento installation. Upload the directory intelligentpayments from the module-Net_Intelligentpayment\vendor\ directory from
your desktop to the server into the directory vendor in your Magento root.
6. Open SSH connection (you can use putty for this and you may need assistance from a web developer) and locate the root of your Magento installation, then run each of the
following commands, waiting for each command to complete fully before running the next:
php -dmemory_limit=5G bin/magento module:status (to check if available or not)
php -dmemory_limit=5G bin/magento module:enable --clear-static-content IntelligentPayments_PaymentGateway
php -dmemory_limit=6G bin/magento setup:upgrade
php -dmemory_limit=6G bin/magento setup:di:compile
php -dmemory_limit=6G bin/magento setup:static-content:deploy
php -dmemory_limit=6G bin/magento -f setup:static-content:deploy
Other commands to note in case after the above don’t work:
php -dmemory_limit=6G bin/magento deploy:mode:set developer
php -dmemory_limit=6G bin/magento cache:flush
php -dmemory_limit=6G bin/magento -f setup:static-content:deploy en_GB
6. Login to your Magento backend to check installation is successful go to stores > settings > configuration > sales > payment methods and look for Moneta, if you see it then installation was successful if not continue with the rest of the steps below.
7. Login to your Magento backend and go to system > web setup wizard > module manager and look for the Moneta module and enable it.
8. You may also need to flush your cache now also, this can be done in system > cache management and click the flush cache button.
9. You may also need to re-index your data now also, this can be done in system > index management and select all values by pressing select all button and then submit the changes
with submit button on the right.
10. To check installation is successful go to stores > settings > configuration > sales > payment methods and look for Moneta, if you see it then installation was successful.
# Configuration
1. Once installed and you are logged into the Magento backend go to stores > settings > configuration > sales > payment methods > Moneta.
2. You will see the form fields above which must be populated. At the end of the document we have included the relevant test details for you. Please enter them here and click save. It is now installed, and you can begin testing.
3. Once finished click Save Config. We also recommend at this point you clear Magento cache, browser cache and also reindex the data one more time. You can now carry out some
test transactions.
4. When an order/payment is received go to sales => orders and click on an order. To tell payment has been received the order should show under notes for this Order the text
Captured amount of €x.xx online. Transaction ID: "xxxxxxxxx" and you should also see an invoice marked as paid under invoices. You should also check the IPG back office.

# Clearing Magento cache
1. Go to System > Cache Management
2. Select all blocks by pressing Select All button and press Submit button
3. Magento has additional tools to clear different caches, we suggest you also flush Magento Cache (button top right) which clears files from Magento installation var/cache directory which
Magento installation created itself.

Re-indexing Magento data
1. Go to System -> Index Management
2. Select all values by pressing Select All button and then submit the changes with Submit button on the right.

# Refunds
For paid transactions you can create refunds and send them automatically to Moneta back office from Magento. To do this open an order and click on Invoices > click on the relevant
invoice and click credit memo highlighted in yellow below.
Once page has reloaded scroll to the bottom and click the refund button (not the refund offline) and you will see a confirmation of refund, please verify this later in the back office.
