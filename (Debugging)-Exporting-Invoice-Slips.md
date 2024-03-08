## Generating Invoices

From the WooCommerce orders page `./wp-admin/admin.php?page=wc-orders`, you can generate PDF invoices for a number of orders.

![image](https://github.com/neilzilla/chipex-db-colours/assets/13833017/a558e3a4-7858-4c23-bad1-d0c2d604b133)

This gets the order data, combines it into an object, fills in the HTML template (handlebars) with that data, and then opens it in a Chrome instance, and saves a PDF, like:

```mermaid
flowchart TD
    IDS[Order IDs]-->|WooCommerce code| PHP[PHP Array]
    PHP-->|Handlebars via invoice.hbs| HTML[HTML - invoice.html]
    HTML-->|Chrome-php| PDF[PDF - invoice.pdf]
```

By default, this will produce a PDF on a URL similar to

`./wp-admin/admin.php?page=wc-orders&action=generate_invoices&paged=1&id%5B%5D=63&id%5B%5D=60`

You can add `&dbc_debug=<debug_type>` to that URL to return at earlier steps than the PDF.

Return as JSON: add `&dbc_debug=json`

```json
[
  {
    "id": 63,
    "parent_id": 0,
    "status": "processing",
    "currency": "GBP",
    "version": "8.5.1",
...
```

Return as HTML: add `&dbc_debug=html`

## Getting WooCommerce data

See <https://stackoverflow.com/questions/39401393/how-to-get-woocommerce-order-details/44708344#44708344> or otherwise to see how to get all WooCommerce data.