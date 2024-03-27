1. Add payment method configuration to `etc/config.xml`
2. Add payment method facade dependency tree configuration to `etc/di.xml`
3. Add payment method keys to `Util/PaymentMethod.php`
4. Add payment method js component in `view/frontend/web/js/view/payment/method-renderer` folder, with corresponding file name. This is where you can add custom logic for specific payment method.
5. Add payment method (register) to payment method renderer list in `view/frontend/web/js/view/payment/betterpayment-payments.js`.
6. Add payment method checkout layout xml configuration to `view/frontend/layout/checkout_index_index.xml` file with `isBillingAddressRequired` flag turned on.
7. If exists, include payment method specific html in `view/frontend/web/template/payment/default.html` via _ko_ template.
8. If configuration value needed in html/js component, you need to provide it in `Model/Ui/ConfigProvider.php` class to utilize as `window.checkoutConfig` value in js component.