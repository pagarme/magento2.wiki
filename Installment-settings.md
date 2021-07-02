***
***To protect your store data, we recommend doing the procedures described here in a development environment.***
***
You can access Pagar.me Magento Integration Module settings by clicking on Pagar.me, in left menu of the page Payment Methos. scroll down to Other Payment Methods > Pagar.me > Payment methods(Configure) > Credit Card > Installments. This is the Installments screen:

### 1) If advanced settings disabled (PSP clients):


### 2) If advanced settings enabled (Gateway clients):




![Installment Settings](https://i.imgur.com/qEKhMkr.png)

#### _Default configuration - Applicable to all brands_ section

Here you can set general installments configuration. As described in the section name, all the configurations set on it will be applicable to all credit card brands.

* _Default configuration for all brands_: If it is disable, the brand installment settings, with the same settings described here, will be showed on each brand section.
* _Max number of installments_: Max number of installments (Max size 12 for PSP clients. Max size 24 for Gateway clients).
* _Min installment amount_: Minimum amount that a installment can assume.
* _Enable Interest_: Enables or disables the interest setting for this type of installment.
* _Initial interest rate (%)_: Initial interest rate in percent. In this field, you must insert **only numbers**, **without the percent (%) symbol**, and it's decimal separator must be a **dot (.)**, not a comma (,). See the example image bellow:
* _Incremental interest rate (%)_: Iterest rate , in percent, that will be added to initial interest in each of installments after the first. This field should be filled as the Interest field, as described above.
* _Number of installments without interest_: Max number of installments that the interest will not be applied.

Let's say you filled the settings like the following example image:

![Example settings](https://i.imgur.com/DqRvtYX.png)

So, you will have:

| Installments number | Interest rate
| --- | ---
| 1x | Without interest
| 2x | Without interest
| 3x | Without interest
| 4x | 1.5%
| 5x | 2.0%
| 6x | 2.5%

### _Credit card brand_ sections

If you disable **Default configuration - Applicable to all brands**, the **installment settings per brand** mode will be enabled, and you will see a screen like this:

![Installment settings per brand](https://i.imgur.com/1DRlD1w.png)

The configurations are similar to **Default configuration - Applicable to all brands** section, except for:

* _Enable_: Set if the credit card brand will be accepted in the credit card payment methods. If it is enabled with **Default configuration disabled**, the installment settings of the brand will be showed. On the other hand, if it is enabled with **Default configuration enabled**, the installment settings of the brand will be those set by default.

Following the settings defined on the last example image, the result will be:

* _Visa_ brand:

| Installments number | Interest rate
| --- | ---
| 1x | Without interest
| 2x | 1%
| 3x | 2%
| 4x | 3%

* _Mastercard_ brand:

| Installments number | Interest rate
| --- | ---
| 1x | Without interest
| 2x | Without interest
| 3x | Without interest
| 4x | 2%
| 5x | 4%
| 6x | 6%
| 7x | 8%
| 8x | 10%
| 9x | 12%
| 10x| 14%
| 11x| 16%
| 12x| 18%

* _Cabal_ brand: will not be accepted.
