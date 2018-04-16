## Simple examples

Imagine we have the following data available **(don't skip this part)**
```javascript
$amount = 5000; //Is in USD currency and is in smallest denomination (cents). ($amount = 5000 == 50 Dollars)

$formNonce = 'some nonce'; //nonce reference => https://docs.connect.squareup.com/articles/adding-payment-form

$location_id = 'some location id'; //$location_id is id of a location from Square

$currency = 'USD'; //available currencies => https://docs.connect.squareup.com/api/connect/v2/?q=currency#type-currency

$options = [
  'amount' => $amount,
  'card_nonce' => $formNonce,
  'location_id' => $locationd_id,
  'currency' => $currency
];
```

## Charge
```javascript
Square::charge($options); // Simple charge
```