these shortcodes work on the manufacturer page (e.g., `/brands/acura/`) or the model page (e.g., `/brands/acura/legend/`)

1. [Special Codes](#special-codes)
	1. [model-list](#model-list)
		1. [via PHP](#via-php)
		2. [via WordPress shortcode](#via-wordpress-shortcode)
	2. [favourite-colours](#favourite-colours)
		1. [via PHP](#via-php-1)
		2. [via WordPress shortcode](#via-wordpress-shortcode-1)
	3. [colour-families](#colour-families)
		1. [via PHP](#via-php-2)
		2. [via WordPress shortcode](#via-wordpress-shortcode-2)
	4. [code-locations](#code-locations)
		1. [via PHP](#via-php-3)
		2. [via WordPress shortcode](#via-wordpress-shortcode-3)
	5. [faqs](#faqs)
		1. [via PHP](#via-php-4)
		2. [via WordPress shortcode](#via-wordpress-shortcode-4)
2. [Text codes](#text-codes)
	1. [via PHP](#via-php-4)
	2. [via WordPress shortcode](#via-wordpress-shortcode-4)
3. [Image codes](#image-codes)
	1. [via PHP](#via-php-5)
	2. [via WordPress shortcode](#via-wordpress-shortcode-5)
4. [Multi codes](#multi-codes)
	1. [via PHP](#via-php-6)
	2. [via WordPress shortcode](#via-wordpress-shortcode-6)


## Special Codes

### model-list

#### via PHP

```php
$logo = dbc_manufacturer_copy('model-list');

// returns an array of arrays eg. below
[
  [
    "manufacturer" => "BMW",
    "manufacturer_slug" => "bmw",
    "model" => "1-Series",
    "model_slug" => "1-series",
    "url" => "/testing/bmw/1-series"
  ],
  [...]
]
```

#### via WordPress shortcode

```html
[chipex-manufacturer type="model-list"]

<!-- outputs list of models as html shown below -->
<ul class="shortcode-model-list">
    <li class="shortcode-model-list-item">
        <a href="/testing/bmw/1-series" data-bcup-haslogintext="no">BMW 1-Series</a>
    </li>
    [...]
</ul>
```

### favourite-colours

This returns the 5 colours tagged as favourites in the colour database, or as a fallback, the 5 colours that appear the most in the database.

#### via PHP

```php
$logo = dbc_manufacturer_copy('favourite-colours');

// returns an array of arrays eg. below
[
  [
    "manufacturer" => 'RENAULT',
    "manufacturer_slug" => 'renault',
    "colour" => 'ROUGE',
    "colour_slug" => 'rouge-705',
    "hex" => '#C52029',
    "code" => '705',
    "favourite" => 0,
    "occurences" => '345',
    "url" => '/brands/renault/rouge-705',
  ],
  [...]
]
```

#### via WordPress shortcode

```html
[chipex-manufacturer type="favourite-colours"]

<!-- outputs list of models as html shown below -->
<ul class="shortcode-favourite-colours">
    <li class="shortcode-favourite-colours-item">
        <a href="/brands/renault/rouge-705">RENAULT ROUGE (705)</a>
    </li>
    [...]
</ul>
```

### colour-families

```php
$logo = dbc_manufacturer_copy('colour-families');

// returns an array of arrays eg. below
[
  [
    "manufacturer" => 'Renault',
    "manufacturer_slug" => 'renault',
    "colourfamily" => 'Red',
    "colourfamily_slug" => 'red',
    "url" => '/brands/renault/colours/red/',
  ],
  [...]
]
```

#### via WordPress shortcode

```html
[chipex-manufacturer type="colour-families"]

<!-- outputs list of models as html shown below -->
<ul class="shortcode-colour-families">
    <li class="shortcode-colour-families-item">
        <a href="/brands/renault/colours/red">Renault Red</a>
    </li>
    [...]
</ul>
```

### code-locations

#### via PHP

```php
$logo = dbc_manufacturer_copy('code-locations');

// returns a string eg. below
[
  [
      "model" => "1 - 3 - 5 - 6 -7 ",
      "position" => "ON THE ENGINE COLUMN / POST | DRIVER SIDE DOOR"
  ],
  [
    "model" => "X3 - X5 - Z4"
    "position" => "INSIDE THE ENGINE COMPARTMENT"
  ],
  [...]
]
```

#### via WordPress shortcode

```html
[chipex-manufacturer type="code-locations"]

<!-- outputs plain text as below -->
<table class="paint-code-locations">
    <thead>
        <tr>
            <td>Model</td>
            <td>Position of the Colour Label</td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1 - 3 - 5 - 6 -7 </td>
            <td>ON THE ENGINE COLUMN / POST | DRIVER SIDE DOOR</td>
        </tr>
        <tr>
            <td>X3 - X5 - Z4</td>
            <td>INSIDE THE ENGINE COMPARTMENT</td>
        </tr>
    </tbody>
</table>
```

### faqs

#### via PHP

```php
$logo = dbc_manufacturer_copy('faqs');

// returns a string eg. below
[
  [
    "heading" => "This is a heading 1"
    "text" => "This is some content for the FAQ 1"
  ],
    [
    "heading" => "This is a heading 2"
    "text" => "This is some content for the FAQ 2"
  ],
  [
    "heading" => "This is a heading 3"
    "text" => "This is some content for the FAQ 3"
  ],
  [
    "heading" => "This is a heading 4"
    "text" => "This is some content for the FAQ 4"
  ]
]
```

#### via WordPress shortcode

```html
[chipex-manufacturer type="faq-text"]

<!-- outputs plain text  as below -->
<section class="shortcode-faqs">
    <details class="faq-item">
        <summary>This is a heading 1</summary>
        <p>This is some content for the FAQ 1</p>
    </details>
    <details class="faq-item">
        <summary>This is a heading 2</summary>
        <p>This is some content for the FAQ 2</p>
    </details>
    <details class="faq-item">
        <summary>This is a heading 3</summary>
        <p>This is some content for the FAQ 3</p>
    </details>
    <details class="faq-item">
        <summary>This is a heading 4</summary>
        <p>This is some content for the FAQ 4</p>
    </details>
</section>
```

## Text codes

There are many of these. They change per site-template (see the [marked up PDF](https://github.com/chipex-biscuits/dynamic-page-copy/tree/main/) or the [YAML schema files](https://github.com/chipex-biscuits/chipex-db-colours/tree/main/schema)), and return plaintext

For example, for the Chipex.COM template (numbers match the pictures below)

- `seo-description`
- 2 `hero-title`
- 3 `hero-subtitle`
- 5 `kit-heading`
- 6 `kit-text`
- 7 `order-now`
- 9 `model-list-heading`
- 11 `how-it-works-heading`
- 12 `how-it-works-text`
- 13 `find-your-code-heading`
- 14 `find-your-code-text`
- 15 `where-to-find-heading`
- 16 `where-to-find-text`
- 17 `code-location-heading`
- 18 `code-location-text-1`
- 19 `code-location-model-heading`
- 20 `code-location-position-heading`
- 22 `code-location-text-2`
- 24 `faq-heading`
- 25 `faq-text`

### via PHP

```php
$logo = dbc_manufacturer_copy('seo-description');
// returns a string as below
"Something something BMW touch up paint...."
```

### via WordPress shortcode

```html
[chipex-manufacturer type="seo-description1"]
<!-- outputs plain text as below -->
Something something BMW touch up paint....
```

## Image codes

There are a few of these, for example for the Chipex.COM template ((numbers match the pictures below)

- 1 `logo`
- 4 `hero-image`
- 8 `kit-image`

### via PHP

```php
$logo = dbc_manufacturer_copy('logo');

// returns an array eg. below
[
    "image_id"=> "41",
    "src" => "http://multisite.test/wp-content/uploads/2023/12/bmw_white.png",
    "width" => 300,
    "height" => 300
]
```

### via WordPress shortcode

```html
[chipex-manufacturer type="logo"]

<!-- outputs html image element as below -->
<img width="300" height="300" src="http://multisite.test/wp-content/uploads/2023/12/bmw_white.png" class="attachment-full size-full" alt="" decoding="async" fetchpriority="high" srcset="http://multisite.test/wp-content/uploads/2023/12/bmw_white.png 300w, http://multisite.test/wp-content/uploads/2023/12/bmw_white-150x150.png 150w, http://multisite.test/wp-content/uploads/2023/12/bmw_white-100x100.png 100w" sizes="(max-width: 300px) 100vw, 300px" style="width:100%;height:100%;max-width:300px;">
```


## Multi codes

Some shortcodes return multiple results, for example:

- 23 `code-location-images`

### via PHP

```php
$logo = dbc_manufacturer_copy('code-location-images');

// returns a string eg. below
[
  [
    "image_id" => "43",
    "src" => "http://multisite.test/wp-content/uploads/2023/12/location-1.jpg",
    "width" => 800,
    "height" => 548
  ],
  [
    "image_id" => "48",
    "src" => "http://multisite.test/wp-content/uploads/2023/12/location-2.jpg",
    "width" => 500,
    "height" => 485
  ],
  [...]
]
```

### via WordPress shortcode

```html
[chipex-manufacturer type="code-location-images"]

<!-- outputs plain text  as below -->
<ul class="shortcode-code-location-images">
    <li class="shortcode-code-location-images-item">
        <img width="800" height="548" src="http://multisite.test/wp-content/uploads/2023/12/location-1.jpg" class="attachment-full size-full" alt="" decoding="async" loading="lazy" srcset="http://multisite.test/wp-content/uploads/2023/12/location-1.jpg 800w, http://multisite.test/wp-content/uploads/2023/12/location-1-300x206.jpg 300w, http://multisite.test/wp-content/uploads/2023/12/location-1-768x526.jpg 768w, http://multisite.test/wp-content/uploads/2023/12/location-1-600x411.jpg 600w" sizes="(max-width: 800px) 100vw, 800px" style="width:100%;height:68.5%;max-width:800px;">
    </li>
    <li class="shortcode-code-location-images-item">
        <img width="500" height="485" src="http://multisite.test/wp-content/uploads/2023/12/location-2.jpg" class="attachment-full size-full" alt="" decoding="async" loading="lazy" srcset="http://multisite.test/wp-content/uploads/2023/12/location-2.jpg 500w, http://multisite.test/wp-content/uploads/2023/12/location-2-300x291.jpg 300w" sizes="(max-width: 500px) 100vw, 500px" style="width:100%;height:97%;max-width:500px;">
    </li>
</ul>
```













![Pasted image 20231211144722](https://github.com/neilzilla/chipex-db-colours/assets/903045/1044940c-fe5b-4fc3-9da7-0fff82ed58a1)

![Pasted image 20231212115346](https://github.com/neilzilla/chipex-db-colours/assets/903045/ecc63eb2-d5f1-4f19-8bd2-f24622f68304)

![Pasted image 20231212153201](https://github.com/neilzilla/chipex-db-colours/assets/903045/ad12e0ac-dffc-4ca1-b9e5-fab7c53ec9af)

![Pasted image 20231212155543](https://github.com/neilzilla/chipex-db-colours/assets/903045/04315456-9188-436e-b3e9-c6f494535c6e)

![Pasted image 20231213192424](https://github.com/neilzilla/chipex-db-colours/assets/903045/e753aa38-bd7f-4c6d-b27e-f105e5516d15)

![Pasted image 20231214122351](https://github.com/neilzilla/chipex-db-colours/assets/903045/5f940e5c-53d0-4675-b4d9-3efb97fb3af6)
