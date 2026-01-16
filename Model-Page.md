# Model Page Functions
## Model Page Info
This function will get the basic information driving the page - the manufacturer and model data detected from the url path.

```php
$model_page = dbc_get_model_page();

// returns false if not a model page, or the below array

[
  "brand" => "BMW", // deprecated, use manufacturer instead
  "brand_slug" => "bmw", // deprecated, use manufacturer_slug instead
  "manufacturer" => "BMW",
  "manufacturer_slug" => "bmw",
  "model" => "1-Series",
  "model_slug" => "1-series",
  "year" => 200 // returns null if no year is set in querystring
]

```
# Model Page Shortcodes
The majority of data is provided by these shortcodes and their accompanying functions.

These will return empty strings if used on non model pages.

## 1. Model Heading
### model-heading

##### Functional

```php
$colours = dbc_model_copy('model-heading');

// returns a string eg. below
"This is the model page"
```

##### Shortcode

```html
[chipex-model type="model-heading"]

<!-- outputs text element as below -->
"This is the model page"
```

## 2. Model Content Top
### model-content-top

##### Functional

```php
$colours = dbc_model_copy('model-content-top');

// returns a string eg. below
"This is the model page content for the top of the page<br>
Example text"
```

##### Shortcode

```html
[chipex-model type="model-content-top"]

<!-- outputs text element as below -->
"This is the model page content for the top of the page<br>
Example text"
```
## 3. Model Content Bottom
### model-content-bottom

##### Functional

```php
$colours = dbc_model_copy('model-content-bottom');

// returns a string eg. below
"This is the model page content for the bottom of the page<br>
Example text"
```

##### Shortcode

```html
[chipex-model type="model-content-bottom"]

<!-- outputs text element as below -->
"This is the model page content for the bottom of the page<br>
Example text"
```

## 4. Colour List
### colour-list

##### Functional

Special cases:

- change the `De-duplicate colours with images` setting on the plugin settings pages to split colours by distinct `image_path`s.
    - `image_path` must be prepended with the relevant CDN where the images are hosted, i.e., `https://cdn.chipex.com/bicycle/` for bicycle images.
- This shortcode can also be used on the product page when there is only one model per-product. It will not work on the product page when there is more than one model with the same colour.
- This shortcode can also be used on colour family pages, where it queries (e.g.,) all "blue" colours instead of all colours for one model
- For colour families, be sure to use `array_key_exists("colourfamily", $color)` as `colourfamily` might not exist.

```php
$colours = dbc_model_copy('colour-list');

// returns an array eg. below
[
  [
    "manufacturer" => "BMW",
    "manufacturer_slug" => "bmw",
    "model" => "1-Series",
    "model_slug" => "1-series",
    "colour" => "Alpine White",
    "colour_slug" => "alpine-white-300",
    "hex" => "#F9FBFD",
    "code" => "300",
    "url" => "/brands/bmw/alpine-white-300/",
    "image_path" => "images2.giant-bicycles.com/w_2000,q_80/dbuqxmjgvgskfetsvk2g/2310162118.jpg",
    "colourfamily" => "Red",
    "colourfamily_slug" => "red",
  ]
  ...
]
```

##### Shortcode

```html
[chipex-model type="colour-list"]

<!-- outputs html image element as below -->
<ul>
  <li>
    <a href="//bmw/alpine-white-300">Alpine White 300</a>
  </li>
  <li>
    <a href="//bmw/black-sapphire-metallic-475">Black Sapphire Metallic 475</a>
  </li>
  ...
</ul>
```

## 4. Year List
### year-list

##### Functional

```php
$years = dbc_model_copy('year-list');

// returns an array eg. below
[
  [
    "name" => 2008,
    "slug" => 2008,
    "url" => "/brands/bmw/1-series?year=2008"
  ]
  ...
]
```

##### Shortcode

```html
[chipex-model type="year-list"]

<!-- outputs html image element as below -->
<ul>
  <li>
    <a href="/testing/bmw/1-series?year=2013">
      <div>2013</div>
    </a>
  </li>
  <li>
    <a href="/testing/bmw/1-series?year=2012">
      <div>2012</div>
    </a>
  </li>
  <li>
    <a href="/testing/bmw/1-series?year=2011">
      <div>2011</div>
    </a>
  </li>
  ...
</ul>
```