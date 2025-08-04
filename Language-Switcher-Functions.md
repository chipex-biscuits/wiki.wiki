## Function

The hreflangs plugin (github / wiki) provides a function to make a language switcher from the current active hreflangs:

```php
<?php
$language_pages = multihreflangs_get_all_language_pages()
```

## Return Values

The return values look like this:

```text
Array ( 
    [0] => Array ( 
        [language] => en 
        [url] => 
        [root_url] => https://chipex.co.uk/ 
        [use] => root_url 
        [current] => 
    ) 
    [1] => Array ( 
        [language] => en-au 
        [url] => 
        [root_url] => https://au.chipex.com/ 
        [use] => root_url 
        [current] => 
    ) 
    [2] => Array ( 
        [language] => de-de 
        [url] => https://de.chipex.com/alle-automarken/datsun/ 
        [root_url] => https://de.chipex.com/ 
        [use] => url 
        [current] => 
    ) 
    [3] => Array ( 
        [language] => en-ie 
        [url] => https://eu.chipex.com/brands/datsun/ 
        [root_url] => https://eu.chipex.com/ 
        [use] => url 
        [current] => 
    ) 
    [4] => Array ( 
        [language] => fr-fr 
        [url] => https://fr.chipex.com/toutes-les-marques-de-voitures/datsun/ 
        [root_url] => https://fr.chipex.com/ 
        [use] => url 
        [current] => 1 
    ) 
    [5] => Array ( 
        [language] => en-us 
        [url] => 
        [root_url] => https://chipex.com/ 
        [use] => root_url 
        [current] => 
    )
)
```

## Usage Example

The function can be used to make a language switcher. e.g., here is one:

This code is called from the page `https://fr.chipex.com/toutes-les-marques-de-voitures/datsun/` on the `fr-fr` language site.

<img width="290" height="342" alt="image" src="https://github.com/user-attachments/assets/e58b2c7c-1e04-4cc8-9418-3e1cbc77423c" />

```php
<?php
$language_pages = multihreflangs_get_all_language_pages();

/**
 * unicode flags ;]
 * use country code like
 * A is &#127462;
 * B is &#127463;
 * etc.
 * French flag is: FR, is: &#127467;&#127479;
 * so to go from str to code, add 127461 to the ord() of the lowercase
 */
function lang_to_unicode_flag($lang)
{
    # special cases
    if ($lang == "en") {
        $lang = "gb";
    }
    return implode("", array_map(function ($c) {
        return "&#" . (ord(strtolower($c)) + 127462 - 97) . ";";
    }, str_split($lang)));
}

echo "<h2>other language versions</h2>";
echo '<ul style="font-size:2rem">';
foreach ($language_pages as $index => $page) {
    echo "<li>";
    $language = substr($page["language"], -2);
    $link = $page[$page["use"]];
    echo '<a href="' . $link . '">' . lang_to_unicode_flag($language) . '</a>';
    if ($page["current"]) {
        echo "(current)";
    }
    echo "</li>";
}
echo "</ul>";
```