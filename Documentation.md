# Installing the PrestaShop Plugin

**Prerequisites.**

1. AltaPay only supports PrestaShop version 1.6.x
Go to ‘Modules and Services’ > ‘Modules And Services’ and click on “Add a new module” from the top-right corner.

![add_new_module](https://github.com/AltaPay/plugin-prestashop/blob/cypress-test/Docs/Installation/Installing%20the%20PrestaShop.png)

2. Now click on “Choose a file” from the “Add a new module” tab and find the AltaPay.zip file. When you chose the file, click on “Upload the module”.

![upload_module](https://github.com/AltaPay/plugin-prestashop/blob/cypress-test/Docs/Installation/Installing%20the%20PrestaShop_1.png)

3. The module is now successfully imported. To finalize the installation, find the module in the list and click on “Install” to the right of the module.

![install_module](https://github.com/AltaPay/plugin-prestashop/blob/cypress-test/Docs/Installation/Installing%20the%20PrestaShop_2.png)

4. A window will open - click on “Proceed with the installation”. When it’s done, a green bar will be visible and state that the module has been successfully installed.

![installed_successfully](https://github.com/AltaPay/plugin-prestashop/blob/cypress-test/Docs/Installation/Installing%20the%20PrestaShop_3.png)

# Configuring the PrestaShop Plugin

**Prerequisites.**

For testing please use “https://testgateway.altapaysecure.com”

1. Go to ‘Modules and Services’ > ‘Modules and Services’ and find the AltaPay PrestaShop module. This can be done by searching for ‘AltaPay’ or go to ‘Payment and Gateways’ and find the module. 
2. Click on ‘Configure’ for the module. 
3. Now you can enter the credentials for the API user and URL. The default value for the ‘Callback IP address’ doesn’t need to be changed.

![enter_credentials](https://github.com/AltaPay/plugin-prestashop/blob/cypress-test/Docs/Configuration/Configuring%20the%20PrestaShop.png)

4. Now, set up the terminals. At the bottom of the module configuration page, you will find a list of “Terminals”. There is a plus sign which you would need to click, to add a new terminal.

![set_up_terminals](https://github.com/AltaPay/plugin-prestashop/blob/cypress-test/Docs/Configuration/Configuring%20the%20PrestaShop.jpg)

5. When setting up a terminal you must select the icon and name that is going to be shown in the check flow.  The currency must correspond with the currency on the terminal at AltaPay.  The payment type indicates if the money would be captured on reservation (‘Authorize and capture’) or the merchant would have to capture, when delivering the goods.

![terminal_config](https://github.com/AltaPay/plugin-prestashop/blob/cypress-test/Docs/Configuration/Configuring%20the%20PrestaShop_1%20(1).png)

6. When you have set up your terminals you are ready to process transactions through AltaPay.

![verify_terminals](https://github.com/AltaPay/plugin-prestashop/blob/cypress-test/Docs/Configuration/Configuring%20the%20PrestaShop_1.jpg)

![process_transactions](https://github.com/AltaPay/plugin-prestashop/blob/cypress-test/Docs/Configuration/Configuring%20the%20PrestaShop_2.jpg)
