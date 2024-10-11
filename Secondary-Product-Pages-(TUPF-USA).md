TUPF USA has regular kit pages, but also a secondary product page for professional range products.
This is a guide on setting those up.

## Templates
Just as we based our dynamic products on product templates, we do the same with the secondary products.
- a template is made in the theme which displays on the secondary product
- a generic product is created with the correct product variants for the secondary product
- a tricoat version of this product is created if required
- we set this up in the **DB Colour page Settings**

## Old Functions
Just as in the product templates, the same [[Product Page Shortcodes]] apply.

## New Functions
### Get Second Product Link
To get the link to the new product page, we have the following function.
```
dbc_get_second_product_link()
```
This function returns the url to the new product, without the hostname, with trailing slash.
### Is Second Product
```
dbc_is_second_product()
```
This function returns `true/false` `boolean` depending on whether the product displayed is a secondary product.

This function is useful for **displaying the correct template without hardcoding product ids**.
##  Config
Config can be found in the `DB Colour Pages` -> `General Config`

![image](https://github.com/user-attachments/assets/bb28090b-7af9-45d2-838d-2d5c5a046dc8)
