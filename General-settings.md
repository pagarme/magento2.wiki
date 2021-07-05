***
***Before change your production store configuration, we recommend to test these steps in a development or staging environment.***  
***

***
## Magento Customer settings
***


Change the Customer Configuration on your Magento before configure Pagar.me module.

Access on the side menu **"Stores"** > **"Configuration"**, then **"Customers"** > **"Customer Configuration"** on page left menu. 

At section "Name and Address Options", you must set the following configurations:

* _Number of Lines in a Street Address_: Must be **4**.
* _Show Tax/VAT Number_: Must be **Required**.

![Customer Configuration Field Number](https://i.imgur.com/T3w1FSm.png)
![Customer Configuration VatId](https://i.imgur.com/Br2sORb.png)

These fields are required by Pagar.me API.

***
## Module General Settings
***

Access Pagar.me Magento Integration Module settings by clicking on **"Pagar.me" > "Payment Methods"** item, scroll down to **Other Payment Methods > Pagar.me**.

### Integrating on Hub

Start clicking on button **"Integrate With Pagar.me"** to be redirect at Hub Authotization page.

![General Configuration](https://i.imgur.com/6u6ybOO.jpg)

Choose the proper account. All actions and events are required.

Click on button "Autorizar" to save the information and be redirect at Magento 2 to complete the installation.

![Hub Authotization](https://i.imgur.com/9yjLkX0.jpg)

Then all configuration is saved on Magento and the Hub integration is finished.

![Hub Installed](https://i.imgur.com/EyN9fp6.jpg)

You can also [uninstall the hub integration.](https://github.com/pagarme/magento2/wiki/Uninstall-hub)

### Address Customer Config

Fill all following fields with your address field configuration

**Street Attibute:** for example: street_1

**Number Attribute:** for example: street_2

**District Attribute:** for example: street_3

**Complement Attribute:** for example: street_4


This is the **Customer Configuration** screen:


![General Configuration](https://i.imgur.com/0lYKa1M.png)
