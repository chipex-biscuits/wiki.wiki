As there are a lot of manufacturer and model pages, there will undoubtably be a lot of page copy.
This is a system to streamline the importing and exporting of copy for these pages.

# Where to find these options
![image](https://github.com/user-attachments/assets/3442e309-d0ec-43b1-921a-44026093f0b7)

Under the 'DB Colour Pages' menu, there are links to each copy section.

These are defined by Manufacturer and Model for each enabled vehicle type, but all function the same.

**Any copy or imagery stored in these sections can be accessed using shortcodes/functions**

# Direct Editing copy
By clicking the Manufacturer Copy link highlighted above, you will be taken to the Manufacturer Copy Page for cars.  Each type of copy is indicated by an Emoji.

![image](https://github.com/user-attachments/assets/5cb400bf-03a9-4a5f-aae9-ea3ea60a406a)

From here, click on a manufacturer name to be taken to the edit page.

![image](https://github.com/user-attachments/assets/56143561-d733-42d0-8f08-587991489751)

Edit you copy and hit the save button to save (or alternatively, ctrl-enter will work).

**Model Copy functions the same, but you will have to select you Manufacturer and then Model before reaching the Edit copy page**

# Exporting/Importing Copy

![image](https://github.com/user-attachments/assets/9ae5d525-a9f8-4a08-b995-c2d67882dc7c)

## Filling template copy

Given a spreadsheet of "template copy", here's how to fill it into the copy spreadsheets for import.

1. sort sheet by a piece of copy (to put items with no copy at the bottom)
1. add a sheet with the template copy
1. in Sheet2
    1. reference Sheet1 headings with (row 2) `=$Sheet1.A1` and (row 3) `=A1=A2`
    1. change (insert/delete) headings to match
1. in Sheet1
    1. paste `=REGEX($Sheet2.D$4,"\( ?(brand|Brand) ?\)",$B67,"g")` (replace 67 with current row) (for models: `=REGEX(REGEX($Sheet2.F$4,"\( ?(brand|Brand) ?\)",$B852,"g"), "\( ?(model|Model) ?\)", $D852, "g")`) across all non-image empty copy items (delete image columns so there is no danger of accidentally removing them?)
    1. check each copy item (in case "(BRAND)" or something non-regex was replaced
    1. copy entire sheet and "paste special > values only"
1. delete Sheet2
