#### HasCustomers Trait

All methods:

- hasCustomer
- passedTransactions
- openedTransactions
- failedTransactions
- charge
- saveCustomer

All relationships:

- customers
- transactions

```php
/**
 * Retrieve merchant customers.
 *
 * @return \Illuminate\Database\Eloquent\Relations\HasMany
 */
public function customers() {}

/**
 * Retrieve customer if he exists, otherwise return false.
 *
 * @param string $email
 *
 * @return mixed
 */
public function hasCustomer(string $email) {}

/**
 * All transactions.
 *
 * @return \Illuminate\Database\Eloquent\Relations\HasMany
 */
public function transactions() {}

/**
 * Paid transactions.
 *
 * @return \Illuminate\Database\Eloquent\Collection
 */
public function passedTransactions() {}

/**
 * Pending transactions.
 *
 * @return \Illuminate\Database\Eloquent\Collection
 */
public function openedTransactions() {}

/**
 * Failed transactions.
 *
 * @return \Illuminate\Database\Eloquent\Collection
 */
public function failedTransactions() {}

/**
 * Charge a customer.
 *
 * @param float $amount
 * @param string $nonce
 * @param string $location_id
 * @param mixed $customer
 * @param string $currency
 * 
 * @return \Nikolag\Square\Models\Transaction
 */
public function charge(float $amount, string $nonce, string $location_id, $customer = null, string $currency = 'USD') {}

/**
 * Save a customer.
 *
 * @param array $customer
 * 
 * @return void
 */
public function saveCustomer(array $customer) {}
```