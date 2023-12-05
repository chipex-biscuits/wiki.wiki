Table design is as follows

## id
unique id
## language
language for copy
## manufacturer_slug
manufacturer slug
## model_slug
model slug
## page
page identifier, used, for example, if we wanted to retrieve all copy for a manufacturer page.
## multiple
Denotes whether this is a field that can have duplicate entries, eg. when used for FAQ content
## order
When multiple entries, denotes a sorting order.
## key
Content slug - eg. header-copy
## value
The actual content

This should provide the flexibility to allow us to return all copy for say, English, BMW, manufacturer page