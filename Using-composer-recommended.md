Recommended way to install Better Payment Magento plugin is using composer. Follow this document along for step by step
instructions on how to install the plugin in your Magento 2 shop platform.

## Prerequisites

Before installing plugin (module), ensure you have the following prerequisites:

- Magento 2 instance set up and running
- Composer installed globally on your system
- Administrative access to your Magento 2 instance

## Installation Steps

### Step 1: Backup Your Store

Always make sure to create a backup of your store before installing a new module.

### Step 2: Access Your Server

You can do this via SSH. Once you're logged in, navigate to your Magento 2 root directory.

`cd /path/to/your/magento2`

### Step 3: Install Module

Once you have accessed to Magento 2 instance, run the following command in your Magento 2 root directory:

```bash
composer require better-payment/bp-plugin-magento2-api2
```

### Step 4: Enable Module

After the package is installed, enable the module by running the following command:

```bash
bin/magento module:enable BetterPayment_Core
```

### Step 5: Update Database Schema

Update the Magento database schema to include the new module:

```bash
bin/magento setup:upgrade
```

### Step 6: Compile Magento Code

```bash
bin/magento setup:di:compile
```

### Step 7: Deploy Static Content

```bash
bin/magento setup:static-content:deploy
```

### Step 8: Clear the Cache

```bash
bin/magento cache:clean
```

## Verification

To verify that the module is installed and functioning correctly, follow these steps:

1. Log in to your Magento 2 admin panel
2. Navigate to the configuration page's **Sales** section
3. You should see **Better Payment** in the list under that section