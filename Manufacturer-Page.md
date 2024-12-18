these shortcodes work on the manufacturer page (e.g., `/brands/acura/`) or the model page (e.g., `/brands/acura/legend/`)

# Non Visible
### seo-description

##### Functional

```php
$logo = dbc_manufacturer_copy('seo-description');

// returns a string as below
"Something something BMW touch up paint...."
```

##### Shortcode

```html
[chipex-manufacturer type="seo-description1"]

<!-- outputs plain text as below -->
Something something BMW touch up paint....
```


![Pasted image 20231211144722](https://github.com/neilzilla/chipex-db-colours/assets/903045/1044940c-fe5b-4fc3-9da7-0fff82ed58a1)

# 1 Logo
### logo

##### Functional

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

##### Shortcode

```html
[chipex-manufacturer type="logo"]

<!-- outputs html image element as below -->
<img width="300" height="300" src="http://multisite.test/wp-content/uploads/2023/12/bmw_white.png" class="attachment-full size-full" alt="" decoding="async" fetchpriority="high" srcset="http://multisite.test/wp-content/uploads/2023/12/bmw_white.png 300w, http://multisite.test/wp-content/uploads/2023/12/bmw_white-150x150.png 150w, http://multisite.test/wp-content/uploads/2023/12/bmw_white-100x100.png 100w" sizes="(max-width: 300px) 100vw, 300px" style="width:100%;height:100%;max-width:300px;">
```


# 2 Page Title
### hero-title

##### Functional

```php
$logo = dbc_manufacturer_copy('hero-title');

// returns a string as below
"BMW Touch Up Paint"
```

##### Shortcode

```html
[chipex-manufacturer type="hero-title"]

<!-- outputs plain text as below -->
BMW Touch Up Paint
```

## 3 Page Subtitle
### hero-subtitle
##### Functional

```php
$logo = dbc_manufacturer_copy('hero-subtitle');

// returns a string as below
"Touch Up Paint for All BMW Colour Codes"
```

##### Shortcode

```html
[chipex-manufacturer type="hero-subtitle"]

<!-- outputs plain text as below -->
Touch Up Paint for All BMW Colour Codes
```


## 4 Heading Image
### hero-image
##### Functional

```php
$logo = dbc_manufacturer_copy('hero-image');

// returns an array as below
[
	"image_id"=> "43",
	"src" => "http://multisite.test/wp-content/uploads/2023/12/BMW.jpg",
	"width" => 800,
	"height" => 548
]
```

##### Shortcode

```html
[chipex-manufacturer type="hero-image"]

<!-- outputs html element as below -->
<img width="800" height="548" src="http://multisite.test/wp-content/uploads/2023/12/BMW.jpg" class="attachment-full size-full" alt="" decoding="async" srcset="http://multisite.test/wp-content/uploads/2023/12/BMW.jpg 800w, http://multisite.test/wp-content/uploads/2023/12/BMW-300x206.jpg 300w, http://multisite.test/wp-content/uploads/2023/12/BMW-768x526.jpg 768w, http://multisite.test/wp-content/uploads/2023/12/BMW-600x411.jpg 600w" sizes="(max-width: 800px) 100vw, 800px" style="width:100%;height:68.5%;max-width:800px;">
```
![Pasted image 20231212115346](https://github.com/neilzilla/chipex-db-colours/assets/903045/ecc63eb2-d5f1-4f19-8bd2-f24622f68304)

## 5 Kit Heading
### kit-heading
##### Functional

```php
$logo = dbc_manufacturer_copy('kit-heading');

// returns a string eg. below
"At Chipex, we understand how frustrating it can be to see unsightly scratches and chips on your BMW."
```

##### Shortcode

```html
[chipex-manufacturer type="kit-heading"]

<!-- outputs plain text as below -->
At Chipex, we understand how frustrating it can be to see unsightly scratches and chips on your BMW.
```

## 6 Kit Text
### kit-text
##### Functional

```php
$logo = dbc_manufacturer_copy('kit-text');

// returns a string eg. below
"That's why we offer exact match touch up paint for all BMW colour codes. Our touch up paint is specially formulated to match the exact shade of your BMW, ensuring a seamless finish that blends in perfectly with the rest of your car's paintwork.<br />
As one of the best touch up paint suppliers in the business, we're proud to offer a range of BMW touch up paint kits that make it easy to achieve professional-looking results at home. Whether you're looking to touch up minor damage or need to make more extensive repairs, Chipex has you covered."
```

##### Shortcode

```html
[chipex-manufacturer type="kit-text"]

<!-- outputs plain text as below -->
That's why we offer exact match touch up paint for all BMW colour codes. Our touch up paint is specially formulated to match the exact shade of your BMW, ensuring a seamless finish that blends in perfectly with the rest of your car's paintwork.<br />
As one of the best touch up paint suppliers in the business, we're proud to offer a range of BMW touch up paint kits that make it easy to achieve professional-looking results at home. Whether you're looking to touch up minor damage or need to make more extensive repairs, Chipex has you covered.
```

## 7 Order Now
### order-now
##### Functional

```php
$logo = dbc_manufacturer_copy('order-now');

// returns a string eg. below
"Order Now"
```

##### Shortcode

```html
[chipex-manufacturer type="order-now"]

<!-- outputs plain text  as below -->
Order Now
```

## 8 Kit Image
### kit-image
##### Functional

```php
$logo = dbc_manufacturer_copy('kit-image');

// returns an array eg. below
[
	"image_id"=> "48",
	"src" => "http://multisite.test/wp-content/uploads/2023/12/BMW.jpg",
	"width" => 500,
	"height" => 485
]
```

##### Shortcode

```html
[chipex-manufacturer type="hero-image"]

<!-- outputs html element as below -->
<img width="500" height="485" src="http://multisite.test/wp-content/uploads/2023/12/Chipex-Web-Brands.jpg" class="attachment-full size-full" alt="" decoding="async" srcset="http://multisite.test/wp-content/uploads/2023/12/Chipex-Web-Brands.jpg 500w, http://multisite.test/wp-content/uploads/2023/12/Chipex-Web-Brands-300x291.jpg 300w" sizes="(max-width: 500px) 100vw, 500px" style="width:100%;height:97%;max-width:500px;">
```
![Pasted image 20231212153201](https://github.com/neilzilla/chipex-db-colours/assets/903045/ad12e0ac-dffc-4ca1-b9e5-fab7c53ec9af)

## 9 Model List Heading
### model-list-heading

##### Functional

```php
$logo = dbc_manufacturer_copy('model-list-heading');

// returns a string eg. below
"Choose Your BMW Model"
```

##### Shortcode

```html
[chipex-manufacturer type="model-list-heading"]

<!-- outputs plain text as below -->
Choose Your BMW Model
```

## 10 Model List
### model-list

##### Functional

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

##### Shortcode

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
![Pasted image 20231212155543](https://github.com/neilzilla/chipex-db-colours/assets/903045/04315456-9188-436e-b3e9-c6f494535c6e)


## 11 How it Works Heading
### how-it-works-heading

##### Functional

```php
$logo = dbc_manufacturer_copy('how-it-works-heading');

// returns a string eg. below
"How It Works"
```

##### Shortcode

```html
[chipex-manufacturer type="how-it-works-heading"]

<!-- outputs plain text as below -->
How It Works
```

## 12 How it Works Text
### how-it-works-text

##### Functional

```php
$logo = dbc_manufacturer_copy('how-it-works-text');

// returns a string eg. below
"Using Chipex to touch up your BMW's paint is easy. Simply type your registration into our colour code finder tool at the top of the page, and we'll do the rest. Our tool will help you locate the exact colour code for your BMW, making it easy to choose the right touch up paint kit for your needs. <br />
Alternatively, you can locate the colour code in your car itself. We'll show you exactly where to look to find your BMW's colour code, so you can order the right touch up paint kit with confidence."
```

##### Shortcode

```html
[chipex-manufacturer type="how-it-works-text"]

<!-- outputs plain text as below -->
Using Chipex to touch up your BMW's paint is easy. Simply type your registration into our colour code finder tool at the top of the page, and we'll do the rest. Our tool will help you locate the exact colour code for your BMW, making it easy to choose the right touch up paint kit for your needs. <br />
Alternatively, you can locate the colour code in your car itself. We'll show you exactly where to look to find your BMW's colour code, so you can order the right touch up paint kit with confidence.
```

## 13 Find Your Code Heading
### find-your-code-heading

##### Functional

```php
$logo = dbc_manufacturer_copy('find-your-code-heading');

// returns a string eg. below
"Find Your BMW Colour Code With Your Registration"
```

##### Shortcode

```html
[chipex-manufacturer type="find-your-code-heading"]

<!-- outputs plain text  as below -->
Find Your BMW Colour Code With Your Registration
```

## 14 Find Your Code Text
### find-your-code-text

##### Functional

```php
$logo = dbc_manufacturer_copy('find-your-code-text');

// returns a string eg. below
"Our colour code finder tool makes it easy to locate the code using your registration. Simply type in your registration and we'll find the exact code you need for your BMW. With Chipex, you can be confident that you're getting the right touch up paint kit for your car. You’ll find the colour code finder in the yellow box at the top of the page, or you can simply click here."
```
##### Shortcode

```html
[chipex-manufacturer type="find-your-code-text"]

<!-- outputs plain text as below -->
Our colour code finder tool makes it easy to locate the code using your registration. Simply type in your registration and we'll find the exact code you need for your BMW. With Chipex, you can be confident that you're getting the right touch up paint kit for your car. You’ll find the colour code finder in the yellow box at the top of the page, or you can simply click here.
```

![Pasted image 20231213192424](https://github.com/neilzilla/chipex-db-colours/assets/903045/e753aa38-bd7f-4c6d-b27e-f105e5516d15)

## 15 Where to Find Heading
### where-to-find-heading

##### Functional

```php
$logo = dbc_manufacturer_copy('where-to-find-heading');

// returns a string eg. below
"Where to Find Your BMW Colour Code"
```

##### Shortcode

```html
[chipex-manufacturer type="where-to-find-heading"]

<!-- outputs plain text as below -->
Where to Find Your BMW Colour Code
```

## 16 Where to Find Text
### where-to-find-text

##### Functional

```php
$logo = dbc_manufacturer_copy('where-to-find-text');

// returns a string eg. below
"Just like many other car manufacturers, BMW paint codes can be found in several locations throughout the vehicle. However, the most reliable location for finding your BMW's paint code is on the inside of the engine compartment. It's important to note that the location of the paint code may vary depending on the model of your BMW, so you may need to check all the doors to locate the information plate.<br />
You can also find the code in the owner's manual or by contacting your BMW dealer. Whatever method you choose, we'll help you locate the code so you can order the right touch up paint kit for your BMW."
```

##### Shortcode

```html
[chipex-manufacturer type="where-to-find-text"]

<!-- outputs plain text  as below -->
Just like many other car manufacturers, BMW paint codes can be found in several locations throughout the vehicle. However, the most reliable location for finding your BMW's paint code is on the inside of the engine compartment. It's important to note that the location of the paint code may vary depending on the model of your BMW, so you may need to check all the doors to locate the information plate.<br />
You can also find the code in the owner's manual or by contacting your BMW dealer. Whatever method you choose, we'll help you locate the code so you can order the right touch up paint kit for your BMW.
```

## 17 Code Location Heading
### code-location-heading

##### Functional

```php
$logo = dbc_manufacturer_copy('code-location-heading');

// returns a string eg. below
"BMW Paint Code Location"
```

##### Shortcode

```html
[chipex-manufacturer type="code-location-heading"]

<!-- outputs plain text as below -->
BMW Paint Code Location
```

## 18 Code Location Text - 1
### code-location-text-1

##### Functional

```php
$logo = dbc_manufacturer_copy('code-location-text-1');

// returns a string eg. below
"Still not sure where to find your BMW's paint code? Take a look at our handy guide, which includes an image showing where codes can usually be found. With our help, you'll be able to locate the code in no time and get started with your touch up paint kit."
```

##### Shortcode

```html
[chipex-manufacturer type="code-location-text-1"]

<!-- outputs plain text  as below -->
Still not sure where to find your BMW's paint code? Take a look at our handy guide, which includes an image showing where codes can usually be found. With our help, you'll be able to locate the code in no time and get started with your touch up paint kit.
```

## 19 Code Location Model Heading
### code-location-model-heading

##### Functional

```php
$logo = dbc_manufacturer_copy('code-location-model-heading');

// returns a string eg. below
"Model"
```

##### Shortcode

```html
[chipex-manufacturer type="code-location-model-heading"]

<!-- outputs plain text as below -->
Model
```

## 20 Code Location Position Heading
### code-location-position-heading

##### Functional

```php
$logo = dbc_manufacturer_copy('code-location-position-heading');

// returns a string eg. below
"Position of the Colour Label"
```

##### Shortcode

```html
[chipex-manufacturer type="code-location-position-heading"]

<!-- outputs plain text as below -->
Position of the Colour Label
```

## 21 Code Locations
### code-locations

##### Functional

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

##### Shortcode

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

## 22 Code Location Text - 2
### code-location-text-2

##### Functional

```php
$logo = dbc_manufacturer_copy('code-location-text-2');

// returns a string eg. below
"The BMW paint colour code sticker is typically placed under the hood, on the right side of the engine compartment. In case you do not find the paint colour code sticker at first glance, take a look at the strut towers. The BMW touch up paint colour code stickers often display the name of the colour in German or both German and English. The colour code will normally have three digits and sometimes have a slash followed by a fourth digit.<br />
<br />
The colour code can be found in the bottom right corner of the sticker."
```

##### Shortcode

```html
[chipex-manufacturer type="code-location-text-2"]

<!-- outputs plain text  as below -->
The BMW paint colour code sticker is typically placed under the hood, on the right side of the engine compartment. In case you do not find the paint colour code sticker at first glance, take a look at the strut towers. The BMW touch up paint colour code stickers often display the name of the colour in German or both German and English. The colour code will normally have three digits and sometimes have a slash followed by a fourth digit.<br />
<br />
The colour code can be found in the bottom right corner of the sticker.
```

## 23 Code Location Images
### code-location-images

##### Functional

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

##### Shortcode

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
![Pasted image 20231214122351](https://github.com/neilzilla/chipex-db-colours/assets/903045/5f940e5c-53d0-4675-b4d9-3efb97fb3af6)

## 24 FAQ Heading
### faq-heading

##### Functional

```php
$logo = dbc_manufacturer_copy('faq-heading');

// returns a string eg. below
"FAQs"
```

##### Shortcode

```html
[chipex-manufacturer type="faq-heading"]

<!-- outputs plain text as below -->
FAQs
```

## 25 FAQ Text
### faq-text

##### Functional

```php
$logo = dbc_manufacturer_copy('faq-text');

// returns a string eg. below
"Here are some frequently asked questions about using Chipex touch up paint on your BMW:"
```

##### Shortcode

```html
[chipex-manufacturer type="faq-text"]

<!-- outputs plain text as below -->
Here are some frequently asked questions about using Chipex touch up paint on your BMW:
```

## 26 FAQs
### faqs

##### Functional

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

##### Shortcode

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
