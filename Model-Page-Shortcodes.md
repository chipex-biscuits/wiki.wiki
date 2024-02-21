The model page has shortcodes similar to the manufacturer page.

This page will be updated when a design template is found for referencing.

# 1. Colour List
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
