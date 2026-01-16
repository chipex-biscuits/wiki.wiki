# Vehicle Types

```php
// get all possible vehicle types
$vehicle_types = dbc_get_all_vehicle_types()

// get all currently enabled vehicle types
$vehicle_types = function dbc_get_enabled_vehicle_types()

// return values look like [
//        "car",
//        "motorbike"
//    ];
```

## translating vehicle type names

use `dbc_get_vehicle_type_localisation($vehicle_type, $plural=false)` like

```php
dbc_get_vehicle_type_localisation("car"); // "car" / "auto" / "voiture" / etc
dbc_get_vehicle_type_localisation("car", false); // "car" / "auto" / "voiture" / etc
dbc_get_vehicle_type_localisation("car", true); // "cars" / "autos" / "voitures" / etc
dbc_get_vehicle_type_localisation("motorbike", true); // "motorbikes" / "motos" / etc
```

```php
$current_vehicle_types = dbc_get_enabled_vehicle_types();
$vehicles = [];
foreach ($current_vehicle_types as $index => $vt) {
	$translation = dbc_get_vehicle_type_localisation($vt, true);
	$vehicles[$translation] = $vt;
}
// $vehicles = [
//   "cars" => "car",
//   "motorbikes" => "motorbike",
// ]
```


# All Manufacturer Data
### Function
Returns an array of manufacturers and their data, including logo src and url links to manufacturer pages.  Vehicle type can be 'car' or 'motorbike', defaults to 'car' if none provided. Model filter filters to only include manufacturers with the model slug provided (i.e., "wheel-colors")
>[!NOTE]
Alt logo is white
```
// function dbc_get_all_manufacturers($vehicle_type, $model_filter)
$data = dbc_get_all_manufacturers('car');

// returns
[
  [
    "manufacturer" => "Acura",
    "manufacturer_slug" => "acura",
    "logo" => [
      "src"=> "http://multisite.test/wp-content/uploads/2023/12/bmw_black.png",
      "width" => 300,
      "height" => 300,
      "resized" => false
    ],
    "alt_logo" => [
      "src"=> "http://multisite.test/wp-content/uploads/2023/12/bmw_white.png",
      "width" => 300,
      "height" => 300,
      "resized" => false
    ],
    "url" => "http://multisite.test/testing/acura"
  ],
  [
    "manufacturer" => "Alfa Romeo",
    "manufacturer_slug" => "alfa-romeo",
    "logo" => NULL,
    "alt_logo" => NULL,
    "url" => "http://multisite.test/testing/alfa-romeo"
  ],
  ...
```

### Shortcode

```
[chipex-manufacturers]
# or for motorbikes
[chipex-manufacturers vehicle_type="motorbike"]
# or for wheel colors
[chipex-manufacturers model_filter="wheel-colors"]
```

This outputs an unordered list element containing links with titles and logos to each manufacturer page.

```
<ul>
  <a href="http://multisite.test/testing/acura" data-bcup-haslogintext="no">
    <img src="http://multisite.test/wp-content/uploads/2023/12/bmw_white.png">
    <h5>Acura</h5>
  </a>
  <a href="http://multisite.test/testing/alfa-romeo" data-bcup-haslogintext="no">
    <img src="http://multisite.test/wp-content/uploads/woocommerce-placeholder.png">
    <h5>Alfa Romeo</h5>
  </a>
  ...
</ul>
```

# Check if Dynamic Product Page

### Function
returns `Boolean`.
```
$test = dbc_is_db_product();

```
`$test` will equal `true` if it is a database product page, or `false` if it is not.

# Get Manufacturer Logo
### Function
Returns `false` if doesn't exist or error, and array containing image data if exists.
Second argument is vehicle type.
Vehicle type can be 'car' or 'motorbike', defaults to 'car' if none provided.

```
$image = dbc_get_logo('bmw', 'car');
```
Or, white logo
```
$image = dbc_get_alt_logo('bmw');
```
On success, returns:
```
[
  "image_id" => "41",
  "src" => "http://multisite.test/wp-content/uploads/2023/12/bmw_white.png",
  "width" => 300,
  "height" => 300
]
```

# Get Manufacturer, Model or Product Page Data
There are more specific functions for some of this data, but most of the data related to the page can be retrieved using the following functions.

### Manufacturer Page
```
$manufacturer_page = dbc_get_manufacturer_page();

// returns
[
  "brand" => "BMW",
  "brand_slug" => "bmw",
  "vehicle_type" => "car"
]
```

### Model Page
```
$model_page = dbc_get_model_page();

// returns
[
  "brand" => "BMW",
  "brand_slug" => "bmw",
  "model" => "1-Series",
  "model_slug" => "1-series",
  "vehicle_type" => "car",
  "year" => NULL // this will show if year is set
]
```

### Product Page
```
$product_page = dbc_get_product_page();

// returns
[
  "brand" => "BMW"
  "brand_slug" => "bmw"
  "manufacturer" => "BMW"
  "manufacturer_slug" => "bmw"
  "colour" => "Crystal White Pearl Tricoat"
  "colour_slug" => "crystal-white-pearl-tricoat-b96-b97-c02"
  "colour_code" => "B96/B97/C02"
  "colour_hex" => "#F9FBFD"
  "colour_tricoat" => "1",
  "vehicle_type" => "car"
]
```

### Colour Family Page
```
$colourfamily_page = dbc_get_colourfamily_page();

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
