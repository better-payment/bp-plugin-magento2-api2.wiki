Alternatively, if you would like to install our plugin using a ZIP file [instead of composer](), you can follow this document.

Installation of the plugin can be done through a ZIP file which you can download by navigating to [Github Releases](https://github.com/better-payment/bp-plugin-magento2-api2/releases) page of the repository for the plugin.

**Versioning**

We support Magento versions starting from 2.4.6 and our plugin's major versions match the minors of the Magento.

**Instructions**

Here's a step-by-step guide on how to install a this Magento 2 module using a ZIP file:

## Prerequisites

Before installing plugin (module), ensure you have the following:

- Magento 2 instance set up and running
- Composer installed globally on your system
- Administrative access to your Magento 2 instance

## Installation Steps

### Step 1: Backup Your Store

Always make sure to create a backup of your store before installing a new module.

### Step 2: Access Your Server

You can do this via SSH. Once you're logged in, navigate to your Magento 2 root directory.

`cd /path/to/your/magento2`

### Step 3: Download the Magento 2 Module

You need to download the Magento 2 module from https://github.com/better-payment/bp-plugin-magento2-api2/releases. The module should be in a ZIP file format.

### Step 4: Extract the ZIP File

Once you have downloaded the ZIP file, extract it. The extracted folder should contain the module files.

### Step 5: Upload the Module

Upload the extracted module files to your Magento 2 root directory. Copy the Magento extension files into the `app/code` folder. It should be in the `/path/to/your/magento2/app/code/BetterPayment/Core` path. You can do this using cli, an FTP client or through your hosting control panel.

### Step 6: Enable Module

After the package is installed, enable the module by running the following command:

```bash
bin/magento module:enable BetterPayment_Core
```

### Step 7: Update Database Schema

Update the Magento database schema to include the new module:

```bash
bin/magento setup:upgrade
```

### Step 8: Compile Magento Code

```bash
bin/magento setup:di:compile
```

### Step 9: Deploy Static Content

```bash
bin/magento setup:static-content:deploy
```

### Step 10: Clear the Cache

```bash
bin/magento cache:clean
```

## Verification

To verify that the module is installed and functioning correctly, follow these steps:

1. Log in to your Magento 2 admin panel
2. Navigate to the configuration page's **Sales** section
3. You should see **Better Payment** in the list under that section