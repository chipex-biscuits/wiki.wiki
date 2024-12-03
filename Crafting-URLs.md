## Url Format
When dealing with dynamic data, be it manufacturers, models or products, we can craft the urls in the following format.

Each dynamic page url follows this hierarchey
```
/<dynamic-prefix>/<manufacturer>/<model-or-colour>/
```

## Examples
e.g., In the below examples, the dynamic prefix is brands

BMW manufacturer page
```
/brands/bmw/
```

BMW 1 Series model page
```
/brands/bmw/1-series/
```

BMW Crystal White Pearl Tricoat product page
```
/brands/bmw/crystal-white-pearl-tricoat-b96-b97-c02/
```

## Get Url Slug function (previously dbc_get_prefix)
In the above examples and wherever dynamic data is used it is normally obvious where the slugs for manufacturer and model pages originate.

In order to get the prefix to build full urls, we have the below function.
```
dbc_get_url_slug(<vehicle-type>)
```

## Building URLs

Using the above information, we can build a url in the following way.
```php
// url /brands/bmw/1-series
$prefix = $dbc_get_url_slug('car');
$manufacturer = 'bmw'; // get this from manufacturer_slug from e.g., a colour
$model = '1-series'; // get this from model_slug from e.g., a colour
$url = "/$prefix/$manufacturer/$model/"; // always use trailing slash to avoid redirecting
echo $url;

// full url https://chipex.com/brands/bmw/1-series
$prefix = $dbc_get_prefix('car');
$manufacturer = 'bmw'; // get this from manufacturer_slug from e.g., a colour
$model = '1-series'; // get this from model_slug from e.g., a colour
$url = site_url("/$prefix/$manufacturer/$model/"); // site_url function will build full url
echo $url;
```
The colour data returned on a model page now includes the url.
```php
$colours = dbc_model_copy('colour-list');
foreach($colours as $colour){
  // echo full url
  echo site_url($colour['url']);
}

```