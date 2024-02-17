## Keys for shortcodes

- `manufacturer` - Manufacturer
- `manufacturer-slug` - Manufacturer slug, for creating urls or database lookups
- `colour` - Colour name/description
- `colour-slug` - Colour slug for creating urls or database lookups
- `colour-code` - Colour code
- `colour-hex` - Hex code for the colour
- `colour-tricoat` - Returns 1 if tricoat, 0 if not
- `models` - A list of models that colour belongs to
- `years` - A list of years for that colour

## Using Shortcodes
I don't think we will be using shortcodes on product pages, but I've included functionality just in case.
```
Shortcode
[chipex-product type="manufacturer-slug"]

Will output
mercedes-benz
```
For arrays of data, such as year or model, the shortcode will output an unordered list item.

## Using Data Functions
There is a function to return data to be used on the product page, as shown below.
```
Statement
$data = dbc_get_product_info("colour-code");

Will return
$data = "369";
```

Exceptions to these are the list items, such as years and models.
These will return an array of arrays, containing `name` and `slug`.

```php
[
  [
    "name" => "Mercedes Benz,
    "slug" => "mercedes-benz"
  ],
  ...
]

```
Year is also returned in this format, but the name and slug are the same, as they are both numerical.
