# Colourfamily Page Functions
## Model Page Info
This function will get the basic information driving the page - the manufacturer and model data detected from the url path.

```php
$colourfamily_page = dbc_get_colourfamily_page();

// returns false if not a colourfamily page, or the below array

// returns
[
  "brand" => "BMW",
  "brand_slug" => "bmw",
  "manufacturer" => "BMW",
  "manufacturer_slug" => "bmw",
  "colourfamily" => "Red",
  "colourfamily_slug" => "red",
  "vehicle_type" => "car"
]


```
# Colourfamily Page Shortcodes

see model/manufacturer page for better examples of what data these feedback, but in-short, the shortcodes are:

```wordpess
[chipex-colourfamily type="seo-title"]
[chipex-colourfamily type="seo-description"]
[chipex-colourfamily type="header-content"]
[chipex-colourfamily type="section-two-content"]
[chipex-colourfamily type="section-three-content"]
[chipex-colourfamily type="faqs"]
```

```php
dbc_manufacturer_copy('seo-title');
dbc_manufacturer_copy('seo-description');
dbc_manufacturer_copy('header-content');
dbc_manufacturer_copy('section-two-content');
dbc_manufacturer_copy('section-three-content');
dbc_manufacturer_copy('faqs');
```
