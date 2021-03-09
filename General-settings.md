***
### Before module configuration
***

***
***To protect your store data, we recommend doing the procedures described here in a development environment.***  
***
#### Magento Address settings

Before proceeding to module configuration, make sure to set Customer Configuration on your Magento. Access this screen on **Stores > Configurations**, by clicking on **Customers > Customer Configuration** item on left menu. You must set the following configurations, on **Name And Address Options** section:

* _Number of Lines in a Street Address_: Must be **4**.
* _Show Tax/VAT Number_: Must be **Required**.

This fields are required by Pagar.me API for doing proper transactions. See the example image:

![Customer Configuration Field Number](https://i.imgur.com/T3w1FSm.png)
![Customer Configuration VatId](https://i.imgur.com/Br2sORb.png)

***
### Module General Settings
***

You can access Pagar.me Magento Integration Module settings by clicking on **Pagar.me > Payment Methods** item, scroll down to **Other Payment Methods > Pagar.me** . This is the **General Configuration** screen:

![General Configuration](https://i.imgur.com/EkR4FR0.png)

#### _Module Basic Configuration_ section

* _Enabled_: Enable/disable the module.

#### _Api data_ section

* _Secret key [production]_: Should be filled with your production secret key, with the format **sk_xxxxxxxxxxxxxxxx**.
* _Secret key [test]_: Should be filled with your test secret key, with the format **sk_test_xxxxxxxxxxxxxxxx**.
* _Public key [production]_: Should be filled with your production public key, with the format **pk_xxxxxxxxxxxxxxxx**.
* _Public key [test]_: Should be filled with your test public key, with the format **pk_test_xxxxxxxxxxxxxxxx**.

All those keys are provided by Pagar.me.

* _Test mode_: enable/disable test mode. In test mode, the test keys will be used to transact. So, if test mode is disabled, the production keys will be used.


### Customer Config

Fill all following fields with your address field configuration

**Street Attibute:** for example: street_1

**Number Attribute:** for example: street_2

**District Attribute:** for example: street_3

**Complement Attribute:** for example: street_4


This is the **Customer Configuration** screen:


![General Configuration](https://i.imgur.com/0lYKa1M.png)
