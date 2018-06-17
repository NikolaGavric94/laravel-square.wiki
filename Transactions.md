## Transactions

Transactions represent money transfer made, it doesn't matter if that transfer fails, passes or is on hold, the transaction is still saved, with appropriate `status`.

<p align="center" style="text-align: center;">
	<img src="https://image.ibb.co/m5O7fJ/nikolag_transactions_table.png" alt="nikolag laravel square transactions table" title="Nikolag Laravel Square Transactions Table Schema" />
	<br>
	<i>Figure 1. Transactions table</i>
</p>

- **payment__service__type**: Represents type of the payment service used to store this transaction (Required)
- **payment__service__id**: Represents unique identifier stored on Square for this local transaction
- **status**: Can have one of following statuses: `[PENDING, FAILED, PAID]` (Required)
- **amount**: Amount is in smallest [denomination](https://docs.connect.squareup.com/api/connect/v2#type-money) of the currency (Required)
- **currency**: Can be any of the available [currencies](https://docs.connect.squareup.com/api/connect/v2/?q=currency#type-currency) (Required)
- **customer_id**: Unique local identifier of the customer, if customer is set
- **merchant_id**: Unique local identifier of the `User`(merchant), if merchant is set
- **order_id**: Unique local identifier of the `Order`, if order is set
- **created_at**: Timestamp of when transaction was created
- **updated_at**: Timestamp of the last update made on transaction