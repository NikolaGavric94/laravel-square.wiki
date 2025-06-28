#### Square Facade

This is the main facade of this package which is responsible for all interactions with Square API.

Property `$data` in `charge method` is an `array` and **can** have following attributes:

```php
$data = [
    //Is in 'USD' currency and is in smallest denomination (cents). ($amount = 5000 == 50 Dollars)
    'amount' => 5000, //mandatory

    //nonce reference => https://docs.connect.squareup.com/articles/adding-payment-form
    'source_id' => 'some_form_nonce', //mandatory

    //$location_id is id of a location from Square
    'location_id' => 'some_location_id', //mandatory

    //available currencies => https://docs.connect.squareup.com/api/connect/v2/?q=currency#type-currency
    'currency' => 'USD', //optional, default=USD

    //notes
    'note' => 'Some note about this particular charge', //optional

    //some kind of reference id to an object or resource
    'reference_id' => 'some reference to this charge' //optional
]
```

```php
/**
 * Charge a customer.
 *
 * @param array $options
 *
 * @return \Nikolag\Square\Models\Transaction
 * @throws \Nikolag\Square\Exception on non-2xx response
 */
public function charge(array $options) {}

/**
 * Save collected data
 *
 * @return self
 * @throws \Nikolag\Square\Exception on non-2xx response
 */
public function save() {}

/**
 * List locations.
 *
 * @return \Square\Models\ListLocationsResponse
 * @throws ApiException
 */
public function locations() {}

/**
 * Lists the entire catalog.
 *
 * @param array $typesFilter
 *
 * @return array
 * @throws ApiException
 */
public function listCatalog(array $typesFilter = []) {}

/**
 * Payments directly from Square API.
 * Please check: https://developer.squareup.com/reference/square/payments-api/list-payments#query-parameters
 * for options that you can pass to this function.
 *
 * @param array $options
 *
 * @return \Square\Models\ListPaymentsResponse
 * @throws ApiException
 */
public function payments(array $options) {}

/**
 * Add a product to the order.
 *
 * @param mixed $product
 * @param int $quantity
 * @param string $currency
 *
 * @return self
 */
public function addProduct(mixed $product, int $quantity = 1, string $currency = 'USD') {}

/**
 * Setter for order
 *
 * @param mixed $order
 * @param string $locationId
 * @param string $currency
 *
 * @return self
 */
public function setOrder(mixed $order, string $locationId, string $currency = 'USD') {}

/**
 * Getter for customer.
 *
 * @return mixed
 */
public function getCustomer() {}

/**
 * Setter for customer.
 *
 * @param mixed $customer
 * @return self
 */
public function setCustomer(mixed $customer) {}

/**
 * Getter for customer.
 *
 * @return mixed
 */
public function getMerchant() {}

/**
 * Setter for merchant.
 *
 * @param mixed $merchant
 * @return self
 */
public function setMerchant(mixed $merchant) {}

/**
 * Getter for order.
 *
 * @return mixed
 */
public function getOrder() {}

/**
 * Add a fulfillment to the order.
 *
 * @param mixed $fulfillment
 * @return self
 */
public function setFulfillment(mixed $fulfillment) {}

/**
 * Add a recipient to the fulfillment details.
 *
 * @param mixed $recipient
 * @return self
 */
public function setFulfillmentRecipient(mixed $recipient) {}

/**
 * Getter for fulfillment.
 *
 * @return mixed
 */
public function getFulfillment() {}

/**
 * Getter for fulfillment details.
 *
 * @return mixed
 */
public function getFulfillmentDetails() {}

/**
 * Getter for fulfillment recipient.
 *
 * @return mixed
 */
public function getFulfillmentRecipient() {}
```
