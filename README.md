OpenCart 2.3 PayDo Payment Gateway
================================

Version **2.2.1**. Accept payments through PayDo Hosted Page or let customers select an individual PayDo method in the checkout confirmation block. Card details and 3DS are handled on PayDo's payment pages, not by this module.

## Requirements

- OpenCart **2.3.x**. Use the corresponding PayDo module for OpenCart 3 or 4.
- A PHP version compatible with your OpenCart installation, with cURL and JSON available.
- A working HTTPS storefront and a valid server CA certificate bundle. Outbound HTTPS access to `api.paydo.com` and inbound PayDo notifications must be allowed.
- An active PayDo merchant project with the required payment methods and currencies enabled.
- A database user allowed to create/update the module's invoice table (`CREATE`, `ALTER`, `SELECT`, `INSERT`, `UPDATE`) and use MySQL named locks (`GET_LOCK`/`RELEASE_LOCK`). The table is created automatically.
- An OpenCart administrator with permission to access and modify `extension/payment/paydo`.

## Install or upgrade

1. Back up the store files and database. For an upgrade, also record the existing PayDo settings and order status mappings.
2. Download `paydo_payment.ocmod.zip` from the [release you want to install](https://github.com/PaydoW/opencart-v2.3-plugin/releases). Use the installation asset, rather than GitHub's automatically generated source archive.
3. In OpenCart administration, go to **Extensions → Extension Installer** (shown as **Installer** in some menus), click **Upload**, and select the ZIP. Wait for installation to finish.
4. Open **Extensions → Modifications** and click **Refresh**.
5. Go to **Extensions → Extensions**, select **Payments**, and find **Paydo**. On a new installation, click **Install**, then **Edit**. For an upgrade, edit the existing module without uninstalling it.
6. Configure the fields below, click **Save**, and reopen the page to confirm the saved values. Do not enable payments for customers until you have completed a test.

The archive contains `upload/`, `README.md` and `LICENSE`. If your host cannot use OpenCart's installer, extract the ZIP and copy the **contents** of `upload/` into the OpenCart installation root, preserving paths. Do not copy the enclosing `upload` directory as a new folder. Back up any files before overwriting them, refresh modifications, and complete the same setup steps.

Existing settings and invoice records should be retained when replacing files. Check them after upgrading; do not delete the module's database table while payments are outstanding.

## Prepare the PayDo project

### Public key and Secret key — required in every mode

1. Sign in to your PayDo merchant account.
2. Open **Overview → Project (website) details → General information** for the store's project. If your dashboard uses a different layout, open the equivalent project details page.
3. Copy that project's public and secret keys into **Public key** and **Secret key** in OpenCart. Both must belong to the same project.
4. Confirm with PayDo that the project can accept payments in the store's checkout currency and that the desired methods are enabled.

Use the store's own project credentials. Keep **Secret key** and **JWT token** private; redact them from screenshots, logs and support requests.

### Project ID and JWT token — only for synchronizing individual methods

**Project ID** is the project's identifier, also called its application identifier. Obtain it from the same PayDo project's details; ask PayDo support if it is not visible. It is not the public key or a payment method ID.

To obtain **JWT token**, open **Settings → JWT Tokens → Add new token** in your PayDo business account. Select the appropriate token type, set a name and expiry, complete the requested authentication, and copy the token when it is displayed. The account/token must have access to the project. If you configure an IP whitelist, include the store server's outgoing IP. Follow PayDo's [authentication token instructions](https://docs.paydo.com/merchant-account-new/69f2198b41463e729169035d/69f24e1741463e7291754ac2).

Paste the token itself into **JWT token**, without an `Authorization:` or `Bearer ` prefix. These two fields are required for **Sync from PayDo**, not for ordinary Hosted Page payments or payment with methods that have already been synchronized and saved. Replace expired tokens before synchronizing again.

### IPN URL — required for background payment updates

1. Copy the read-only **IPN URL** from the OpenCart Paydo settings.
2. In PayDo, open **IPN / IPN settings**, add a new IPN endpoint, select checkout/payment notifications for the **same project**, and paste the copied URL. Save or create the endpoint and make sure it is active. Do not select transfer or refund notifications for this checkout integration.
3. Ensure PayDo can POST JSON to the URL without store login, HTTP authentication, maintenance screens, redirects or a browser challenge.

For a store installed at its domain root, the URL has this form:

```text
https://shop.example.com/index.php?route=extension/payment/paydo/callback
```

Always use the generated value, especially for a store installed in a subdirectory. If it contains an incorrect domain or scheme, correct the store's HTTPS/base URL configuration first. Recheck the endpoint after moving the store.

PayDo sends notifications to the endpoint configured for the selected project; see its [checkout IPN documentation](https://github.com/PaydoW/paydo-api-doc/blob/main/Checkout/ipn.md). Opening this URL in a browser does not test notification processing: the module expects a POST notification for a saved invoice and verifies it against the PayDo API. An empty HTTP 200 response alone is not proof that an order was updated.

## Configure the module in OpenCart

These are the English labels displayed in **Edit Paydo**. The module also includes Russian translations.

| Field | Required / purpose | What to enter |
| --- | --- | --- |
| **IPN URL** | Required in the PayDo project for background updates; read-only in OpenCart | Copy the generated URL into PayDo's IPN settings. |
| **Public key** | Required in every payment mode | The selected PayDo project's public key. |
| **Secret key** | Required in every payment mode | The same project's secret key, used to sign invoices. |
| **Order success status** | Select for correct order updates | The store status for verified payment, for example **Complete** or **Processing**, according to your fulfilment workflow. |
| **Order pending status** | Select for orders awaiting payment | For example **Pending**; do not map it to a paid status. |
| **Order failed status** | Select for verified payment failures | For example **Failed**. |
| **Status** | Must be **Enabled** to offer Paydo | Enable after configuration; disable to hide it at checkout. |
| **Sort order** | Optional | The position of Paydo among the store's payment methods. |
| **Payment method selection** | Optional; off means ordinary Hosted Page | Enable to show selectable PayDo options inside its checkout confirmation block. |
| **PayDo Hosted Page** | Used only when **Payment method selection** is enabled | Offer the general PayDo page alongside individual methods. Enabled by default when this setting has not previously been saved. |
| **Project ID** | Required only when synchronizing methods | The identifier of the project used by the public/secret keys. |
| **JWT token** | Required only when synchronizing methods | A valid token with access to that project. |
| **Enabled PayDo methods** | Used only with **Payment method selection** | Select the synchronized methods customers may use, then save. |

**Order success status**, **Order pending status** and **Order failed status** are existing OpenCart order statuses, not PayDo API status numbers. Choose distinct mappings appropriate for your store.

### Mode A: ordinary Hosted Page

1. Enter **Public key** and **Secret key**, choose the three order statuses, and configure IPN in PayDo.
2. Leave **Payment method selection** unchecked.
3. Set **Status** to **Enabled** and save.

Customers choose **Paydo** at checkout and click **Pay**. The module creates an invoice without a `paymentMethod` restriction; customers choose among eligible methods on PayDo. **Project ID**, **JWT token** and **Enabled PayDo methods** are not needed in this mode. The **PayDo Hosted Page** checkbox does not affect this mode.

### Mode B: individual methods, with an optional Hosted Page option

1. Complete the same keys, order status and IPN setup.
2. Enable **Payment method selection** to show the additional settings.
3. Fill in **Project ID** and **JWT token**, then click **Sync from PayDo**. Synchronization can use the current form values before the form is saved.
4. In **Enabled PayDo methods**, use **Search payment method...** to find methods by name or ID, then check the methods to offer. Newly synchronized methods are not automatically enabled. Previously selected methods remain selected if they are still available.
5. Keep **PayDo Hosted Page** checked to offer the general hosted page as well, or uncheck it to offer only the selected methods.
6. Set **Status** to **Enabled**, save, and reopen the settings to confirm the choices. At least one individual method or **PayDo Hosted Page** must be enabled.

The customer first selects **Paydo**, then chooses a specific option in the PayDo confirmation block and clicks **Pay**. An individual method's numeric ID is sent with the invoice; the Hosted Page option sends no method ID. Currency, country and project eligibility still determine whether PayDo can complete the selected payment.

For card acquiring, select the enabled card method returned for **your project**. Names such as Cards International, Visa or Mastercard depend on the project; do not copy IDs from another store. The customer is redirected to PayDo's card form, where card details and any 3DS authentication are handled.

After changing projects or enabling/disabling methods in PayDo, synchronize again, review the selections, and save. Methods removed from the synchronized list are no longer offered at checkout.

## Verify the integration with a test payment

There is no sandbox/test-mode switch in this module. Arrange a test-enabled project and payment instructions with PayDo before testing; a payment through a live project may charge real funds.

1. On a staging store, configure the agreed project, credentials, IPN endpoint and status mappings. Use a fresh checkout session and a new order after each configuration change.
2. Start with **Mode A**, add a product, select **Paydo**, and click **Pay**. Confirm that PayDo shows the correct order reference, amount and currency.
3. Complete the payment using the test procedure provided by PayDo and return to the store. A success/return page by itself is not evidence that the payment settled.
4. In **Sales → Orders**, find the order. It should move from **Order pending status** to your configured **Order success status** after server-side confirmation. Check the order history and the matching payment in PayDo.
5. Open **Edit Paydo → Invoices** (the list icon at the top). Match **Order ID**, **Invoice ID**, **Amount** and **Currency**. This page shows the latest 100 locally stored invoice records, not a live PayDo status refresh. **Invoice status** `1` means confirmed paid; **Transaction state** `2` is the module's verified successful state. Blank statuses mean no verified status has been stored yet.
6. Test IPN independently of the return path: for another new test order, finish payment but do not return to the store. Verify that PayDo's notification updates the order. This checks background delivery rather than the browser session.
7. If using **Mode B**, repeat with each method you intend to offer, including the Hosted Page option if enabled. Also test a declined/cancelled payment where the PayDo test procedure supports it; the order must not become paid without API confirmation.

The return route checks the saved invoice for the current checkout session. IPN is still needed when the customer closes the payment page, loses their session or does not return. A verified paid invoice can confirm an order even if the separate checkout-transaction status remains pending. Temporary verification failures can return HTTP 503 so PayDo can retry; repeat notifications should not duplicate the same order status transition.

Repeated clicks reuse the existing invoice for that order. To switch methods after an invoice has been created, place a new order. Do not delete the invoice mapping to force another attempt on an order that may already have been paid.

## Troubleshooting

| Symptom | Checks and next steps |
| --- | --- |
| Installer fails, asks for FTP settings, or reports permissions errors | Use OpenCart's installer configuration and writable paths required by your host, or use the manual file-copy procedure above. Confirm the ZIP is the installation asset and its contents were copied into the store root. |
| Paydo is missing from checkout | Check that it is installed and **Status** is **Enabled**. In selection mode, keep **PayDo Hosted Page** enabled or select at least one currently synchronized method. Refresh modifications and check your theme/custom checkout integration. |
| **Public key is required!** / **Secret key is required!** | Enter both keys from the same project's details, save, and reopen the page. These are required even when JWT synchronization works. |
| **Enter Project ID and JWT token first.** | Supply both fields before clicking **Sync from PayDo**. Neither is required for ordinary Hosted Page payments. |
| Synchronization reports HTTP 401/403 | Check the token's expiry, project access and any server IP whitelist. Enter only the token, without a Bearer prefix. For module permission errors, log in again and check the administrator's access/modify permissions. |
| Synchronization reports HTTP 404/422, another HTTP error, or a request failure | Check **Project ID**, PayDo service availability, server outbound HTTPS, PHP cURL and the CA bundle. An HTTP 200 error message can also mean the response was not valid JSON in the expected format. Do not disable TLS verification. |
| Synchronization returns zero methods or the expected card method is missing | Check that PayDo has enabled methods on that project. Synchronize again after activation, select the returned methods and save. Do not invent a payment method ID. |
| **Please choose a PayDo payment method.** | Choose an option in the PayDo confirmation block. If none are available, review **Enabled PayDo methods** and **PayDo Hosted Page**. A stale/custom checkout may need a reload. |
| **Invoice not created** / **Payment error** | Verify matching project keys, order amount/currency, method eligibility and API connectivity. Use a new order after correcting configuration. Check OpenCart/PHP logs and the browser's failed payment request; never publish credentials or payer details. |
| **An invoice already exists for this order...** | The order already has an invoice for another method. Select the original method or place a new order; do not pay the same order twice. |
| **Payment is being processed. Please try again.** | Another request may hold the order lock. Wait and retry. If persistent, ask the host to check database named-lock support and failed PHP/database requests. |
| Funds were charged, but the order is still pending | Match the invoice and order in PayDo and **Invoices**. Check **Order success status**, the active project IPN URL, notification delivery and server access/error logs. Check for authentication, redirects, maintenance or firewall challenges on the endpoint, then API connectivity and invoice/order/amount/currency/transaction mismatches. Let PayDo retry failed delivery or use its notification resend facility if available; refreshing **Invoices** does not reconcile it. Do not pay again or mark paid solely because the browser returned successfully. |
| Status updates only when the customer returns | The browser return check works, but background IPN may not. Check notification configuration and delivery for the same PayDo project, and repeat the no-return test. |
| HTTP 503 on a notification | API verification may be temporarily unavailable or incomplete, or the order lock is busy. Check connectivity and subsequent PayDo delivery attempts. HTTP 200 without a matching order update still requires checking the invoice association and payload. |

Use **System → Maintenance → Error Logs**, the configured OpenCart storage log directory (normally `system/storage/logs/`), PHP/web-server logs and PayDo notification delivery details. The module has no debug-logging setting or built-in background polling job. In support requests include the module/OpenCart/PHP versions, mode, order ID, invoice ID, timestamps with timezone, error/HTTP status and relevant redacted logs.

## Support

- [Report an issue](https://github.com/PaydoW/opencart-v2.3-plugin/issues)
- [PayDo API documentation](https://github.com/PaydoW/paydo-api-doc)
- [PayDo guides](https://docs.paydo.com/)
- [Contact PayDo support](https://paydo.com/contacts-page-customer-support/)

## Contribute

Report issues or submit pull requests with a description and validation of your changes. Build the installation asset from the repository root using the same command as `.github/workflows/release.yml`:

```sh
zip -r paydo_payment.ocmod.zip upload/ README.md LICENSE -x "*/.DS_Store" "*/__MACOSX/*"
```

Start with no existing output ZIP so obsolete files cannot remain in the archive. Release automation builds this asset when a `v*` tag is pushed.

## License

This open source project is released under the [MIT license](http://opensource.org/licenses/MIT).
Please refer to the [LICENSE](https://github.com/PaydoW/opencart-v2.3-plugin/blob/master/LICENSE) file that came with this project.

## Version 2.2.1

- Expand the installation and upgrade guide, including archive layout and manual installation.
- Document the actual admin fields, required project credentials, optional method synchronization, payment modes and IPN setup.
- Add test-payment verification and troubleshooting instructions for payment creation, notifications and order statuses.

## Version 2.2.0

- PayDo API v3 for invoices, payment methods and transaction verification.
- Optional Hosted Page and individual methods, including project-specific card acquiring.
- Both flat and nested payment-method API responses are supported.
- Card notifications can omit `transaction.state`. A verified paid invoice confirms settlement even when the checkout transaction endpoint still reports pending. Invoice ID, order ID, amount, currency and transaction ID are checked before updating the order.
- Repeated payment requests reuse the saved invoice. To change the method after invoice creation, place a new order.
- The return from PayDo also checks the checkout session's saved invoice through the API, without trusting redirect parameters. Configure the IPN URL for updates when customers do not return to the store.
- Duplicate notifications do not repeat order history; delayed failures cannot reverse a verified payment. Temporary API verification failures return HTTP 503 so PayDo can retry.
- Order amounts are converted using the order's saved OpenCart currency rate before signing.
