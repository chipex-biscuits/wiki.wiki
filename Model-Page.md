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
    "url" => "/brands/bmw/alpine-white-300/"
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