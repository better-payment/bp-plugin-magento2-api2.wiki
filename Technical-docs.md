## How to add new payment method

**1. Add Payment Method Configuration to `etc/config.xml` and `etc/adminhtml/system.xml`**
   - Define the configuration settings for the new payment method in the `etc/config.xml` file. This includes any specific parameters or options required for the payment method. User (shop owner) defined configuration options should be added to `etc/adminhtml/system.xml` file. 

**2. Add Payment Method Facade Dependency Tree Configuration to `etc/di.xml`**
   - Configure the dependency injection for the payment method facade in the `etc/di.xml` file. This ensures that necessary dependencies are injected properly for the payment method to function correctly.

**3. Add Payment Method Keys to `Util/PaymentMethod.php`**
   - Update the `Util/PaymentMethod.php` file to include the necessary keys (internal magento key and payment gateway payment method key) related to the new payment method. This ensures that the payment method is recognized and handled appropriately within the system.

**4. Add Payment Method JS Component**
   - Create a new JavaScript component in the `view/frontend/web/js/view/payment/method-renderer` folder with the corresponding file name for the new payment method. This file will contain custom logic specific to the payment method.

**5. Register Payment Method**
   - Register the new payment method in the payment method renderer list within `view/frontend/web/js/view/payment/betterpayment-payments.js`. This step ensures that the payment method is properly recognized and displayed during checkout.

**6. Configure Payment Method Checkout Layout XML**
   - Add configuration for the new payment method in the checkout layout XML file (`view/frontend/layout/checkout_index_index.xml`). Set the `isBillingAddressRequired` flag to ensure the correct handling of billing address information during checkout.

**7. Add related language keys to csv files in `/i18n` directory.**
   - Language support is provided in separate language files in csv format which has key-value header columns.

**8. Include Payment Method Specific HTML**
   - If necessary, include payment method-specific HTML components (e.g., additional form fields, agreement checkboxes) in `view/frontend/web/template/payment/default.html` using Knockout.js templates.

**9. Provide Configuration Values**
   - If configuration values are required in the HTML or JavaScript component, provide them in the `Model/Ui/ConfigProvider.php` class. These values can then be accessed as `window.checkoutConfig` in the JavaScript component for dynamic behavior.