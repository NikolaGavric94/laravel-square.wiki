## Discounts
Can be applied to both products and orders. When applied to orders, the discount will reflect the price of each individual product rather than the whole order, so if you have 5 products and discount of 20 dollars, each product will get a 4 dollars discount.

<p align="center" style="text-align: center;">
	<img src="https://image.ibb.co/d4kfhH/nikolag_discounts_table.png" alt="nikolag laravel square discounts table" title="Nikolag Laravel Square Discount Table Schema" />
	<br>
	<i>Figure 1. Discounts table</i>
</p>

- **name**: Represents a unique discount name (Required)
- **percentage**: A value of 7.25 corresponds to a percentage of 7.25%. This value range between 0.0 up to 100.0 (Required, if amount not present)
- **amount**: A fixed amount of money in smallest denomination of the currency used (Required, if percentage not present)
- **reference_id**: An optional ID you can associate with the discount for your own purposes
- **reference_type**: An optional class namespace you can associate with the discount for your own purposes

**NOTE:** Single Discount can only have either `percentage` or `amount` field, if both, you'll get an exception.

_If you are still unsure how discounts are applied, you can view it on [official docs](https://docs.connect.squareup.com/articles/orders-api-overview#how-totals-are-calculated)_