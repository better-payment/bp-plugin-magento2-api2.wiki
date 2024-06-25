## Configuration

Make sure the plugin is installed and the payment method is enabled in Stores-->Sales-->Payment Methods.

Collection of DOB or Gender should be enabled, if risk checks are enabled for this payment method in your Better Payment dashboard and requires these fields.

![image (4)](https://github.com/better-payment/bp-plugin-magento2-api2/assets/16888495/4527310a-5dda-4b98-8d71-4eb8e2f95846)


## Payment Flow

Once the customers reach to checkout page they will need to accept the terms and conditions of the legal SEPA mandate text and then enter their IBAN and BIC(optional) to perform the payment.

Once they payment is made after passing risk checks, it will be cleared the next day and sent to the bank.

You should expect to receive status updates for a SEPA transaction within 3 to 4 days of payment being created.

## Test Data

|IBAN|BIC|
|---|---|
|DE89370400440532013000|COBADEFFXXX|

## What to consider?

This payment method should work without any considerations.
