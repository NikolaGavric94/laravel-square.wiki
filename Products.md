## Products
Every `Order` must have at least one product. Each product can have one or more discounts/taxes.

<p align="center" style="text-align: center;">
	<img src="https://image.ibb.co/jOfrpx/nikolag_products_table.png" alt="nikolag laravel square products table" title="Nikolag Laravel Square Products Table Schema" />
	<br>
	<i>Figure 1. Products table</i>
</p>

- **name**: Represents a unique product name (Required)
- **variation_name**: Represents a variation from standard product name, eg. `Short, Long, Large, Small...`
- **note**: Small descriptive text about product, max 50 characters.
- **price**: A fixed amount of money in smallest denomination of the currency used (Required)
- **reference_id**: An optional ID you can associate with the product for your own purposes
- **reference_type**: An optional class namespace you can associate with the product for your own purposes