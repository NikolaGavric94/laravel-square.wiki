## Table of Contents

1. [Overview](#overview)
2. [Examples](#examples)
3. [Managing Fulfillment Details](#managing-fulfillment-details)
4. [Adding fulfillment support to your Order model](#adding-fulfillment-support-to-your-order-model)

## Overview

The fulfillment system in Laravel Square supports three types of order fulfillment:
- **Delivery**: Courier delivery to a recipient's address
- **Pickup**: Customer pickup from a physical location
- **Shipment**: Shipping via carrier services

Each fulfillment type has specific details and validation requirements. The system uses a polymorphic relationship structure to handle different fulfillment detail types efficiently, which aligns with the relationship that the Square API uses to send fulfillment data.

## Examples

### Sample Data Structure

```php
use Square\Models\FulfillmentType;
use Nikolag\Square\Utils\Constants;

//$amount is in USD currency and is in smallest denomination (cents). ($amount = 200 == 2 Dollars)
$amount = 1000;

//nonce reference => https://docs.connect.squareup.com/articles/adding-payment-form
$formNonce = 'some nonce';

//$location_id is id of a location from Square
$location_id = 'some location id';

//note about this order
$note = 'My first order made with Square';

//some kind of reference id to an object or resource
$reference_id = 'client_1_bought_file.pdf';

$options = [
  'amount' => $amount,
  'source_id' => $formNonce,
  'location_id' => $location_id,
  'note' => $note,
  'reference_id' => $reference_id
];

$products = [
  [
    'name' => 'Shirt',
    'variation_name' => 'Large white',
    'note' => 'This note can have maximum of 50 characters.',
    'price' => 440.99,
    'quantity' => 2,
    'reference_id' => '5' //An optional ID to associate the product with an entity ID in your own table
  ],
  [
    'name' => 'Shirt',
    'variation_name' => 'Mid-size yellow',
    'note' => 'This note can have maximum of 50 characters.',
    'quantity' => 1,
    'price' => 118.02
  ],
];

$tax = array(
  'name' => 'Shipping tax',
  'type' => 'INCLUSIVE', //https://docs.connect.squareup.com/api/connect/v2#type-taxinclusiontype
  'percentage' => 5.0,
  'reference_id' => '25' //An optional ID to associate the tax with an entity ID in your own table
);

$discount = array(
  'name' => 'Sale Mania -5 USD',
  'amount' => 500 //It is in the smallest denomination of currency provided (if currency = USD then amount = 500 cents == 5 USD)
);

$order = array(
  'products' => $products
);

// Referenced multiple times in the example below:
$fulfillmentDetails = [
  'type'             => FulfillmentType::DELIVERY,
  'state'            => 'PROPOSED',
  'delivery_details' => [
    'scheduled_type' => Constants::SCHEDULED_TYPE_ASAP,
    'placed_at'      => now(),
    'carrier'        => 'USPS',
  ]
];

$fulfillmentRecipient = [
  'display_name'  => 'John Doe',
  'email_address' => 'johndoe@test.com',
  'phone_number'  => '1234567890',
  'address'       => [
    'address_line_1'                  => '123 Main St',
    'locality'                        => 'San Francisco',
    'administrative_district_level_1' => 'CA',
    'postal_code'                     => '94114',
    'country'                         => 'US',
  ],
];
```

### Facade approach

```php
// See above for $fulfillmentDetails and $fulfillmentRecipient definitions

// Array-based addition of fulfillment details while creating an order
$square = Square::setOrder($order, $location_id)
  ->setFulfillment($fulfillmentDetails)
  ->setFulfillmentRecipient($fulfillmentRecipient)
  ->save();

// Array-based update of fulfillment details to an existing order
$square = Square::setOrder($order, $location_id)->save();
$square->setFulfillment($fulfillmentDetails)
  ->setFulfillmentRecipient($fulfillmentRecipient);
$square->save();

// Model-based addition of fulfillment details while creating an order (create the models first)
$fulfillmentDetailsModel = new FulfillmentDetails($fulfillmentDetails);
$fulfillmentRecipientModel = new FulfillmentRecipient($fulfillmentRecipient);
$square = Square::setOrder($order, $location_id)
  ->setFulfillment($fulfillmentDetailsModel)
  ->setFulfillmentRecipient($fulfillmentRecipientModel)
  ->save();
```

### Trait approach

```php
use Square\Models\FulfillmentType;
use Nikolag\Square\Models\DeliveryDetails;
use Nikolag\Square\Models\Order;
use Nikolag\Square\Models\Recipient;

// Create a new fulfillment (in this case, it's a delivery fulfillment type)
$fulfillment = new Fulfillment([
    'type' => FulfillmentType::DELIVERY
]);

// Create the related details (in this case, we're setting up a delivery fulfillment type)
$delivery = new DeliveryDetails($fulfillmentDetails);

// Create (or retrieve) a recipient
$recipient = new Recipient($fulfillmentRecipient);

// Create (or retrieve) an order
$order = new Order($order);

// First, associate the recipient with the fulfillment details
$deliveryFulfillmentDetails->associate()->associate($recipient);

// Next, associate the fulfillment with the fulfillment details and save
$fulfillment->fulfillmentDetails()->associate($deliveryFulfillmentDetails);
$fulfillment->fulfillmentDetails->save();

// Associate order with the fulfillment
$fulfillment->order()->associate($order);
$fulfillment->save();
```


## Managing Fulfillment Details

### Updating Existing Fulfillments

```php
// Update fulfillment details on existing order
$square = Square::setOrder($order, $location_id)->save();

// Add fulfillment after order creation
$square->setFulfillment($deliveryFulfillment)
    ->setFulfillmentRecipient($recipientData);

$square->save();
```

### Accessing Fulfillment Data

```php
// Get fulfillment from SquareService
$fulfillment = $square->getFulfillment();
$fulfillmentDetails = $square->getFulfillmentDetails();
$recipient = $square->getFulfillmentRecipient();

// Access fulfillment properties
echo $fulfillment->type; // DELIVERY, PICKUP, or SHIPMENT
echo $fulfillment->state; // PROPOSED, RESERVED, PREPARED, etc.
echo $fulfillment->uid; // Square-generated unique ID
```

## Adding fulfillment support to your Order model

In order to integrate fulfillment support to your Order model to create, update, modify or query fulfillments you will
need to utilize the `HasFulfillments` trait.

### HasFulfillments Trait

Add fulfillment functionality to your models:

```php
use Nikolag\Square\Traits\HasFulfillments;

class Order extends Model
{
    use HasFulfillments;

    // Your model implementation
}
```

### Usage

Determine whether or not an order has a specific fulfillment:

```php
$order = Order::find(1);

// Check if order has specific fulfillment
$hasFulfillment = $order->hasFulfillment($fulfillmentModel);
```

or retrieve the fulfillment and it's details

```php
$order = Order::find(1);

// Get all fulfillments for this order
$fulfillments = $order->fulfillments;

// Fulfillment has polymorphic relationship to details
// Returns DeliveryDetails, PickupDetails, or ShipmentDetails
$details = $order->fulfillment->fulfillmentDetails;
```
