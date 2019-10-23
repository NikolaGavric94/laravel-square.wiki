## Simple examples

Imagine we have the following data available **(don't skip this part)**
```php
$amount = 5000; //Is in USD currency and is in smallest denomination (cents). ($amount = 5000 == 50 Dollars)

$formNonce = 'some nonce'; //nonce reference => https://docs.connect.squareup.com/articles/adding-payment-form

$location_id = 'some location id'; //$location_id is id of a location from Square

// optional, default=USD
$currency = 'USD'; //available currencies => https://docs.connect.squareup.com/api/connect/v2/?q=currency#type-currency

// optional
$note = 'This is my first payment to Square with this library'; //note about this charge

//optional
$reference_id = '25'; //some kind of reference id to an object or resource

$options = [
  'amount' => $amount,
  'source_id' => $formNonce,
  'location_id' => $location_id,
  'currency' => $currency,
  'note' => $note,
  'reference_id' => $reference_id
];
```

## Charge
```php
Square::charge($options); // Simple charge
```