## Customers
Each `User`<small>(merchant)</small> can have one or more customers.

<p align="center" style="text-align: center;">
	<img src="https://image.ibb.co/jNHfZd/nikolag_products_table.png" alt="nikolag laravel square customers table" title="Nikolag Laravel Square Customers Table Schema" />
	<br>
	<i>Figure 1. Customers table</i>
</p>

- **payment__service__type**: Represents type of the payment service used to store this customer (Required)
- **payment__service__id**: Represents unique identifier stored on Square for this local customer
- **first_name**: First name of the customer
- **last_name**: Last name of the customer
- **company_name**: Company name if it is supplied
- **nickname**: Nickname or username
- **email**: Unique customer email address (Required)
- **phone**: Phone number of the customer
- **note**: Note about customer
- **created_at**: Timestamp of when customer was created
- **updated_at**: Timestamp of the last update made on customer