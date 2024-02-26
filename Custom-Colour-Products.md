Some products on the old/existing site allow a customer to enter their own Colour information, this is useful if a customer would like a colour we don't have in our database but can still create.

For this, we have products with custom input fields.

## Create a Custom Product using premade options
1. Create the product you wish to use as a custom colour product.
2. Click on Advanced on product settings and check 'Enable Custom Colour'
![image](https://github.com/neilzilla/chipex-db-colours/assets/903045/b3670802-020c-4ec9-b7c0-44e1a22ffc90)

Now when a customer visits this product page, it will show the inputs for the product within the form on the product page.

![image](https://github.com/neilzilla/chipex-db-colours/assets/903045/6eb6d484-fe1a-43e0-9aa5-497d5631dbec)

This can be styled to fit the theme.

## Editing Input Labels
![image](https://github.com/neilzilla/chipex-db-colours/assets/903045/6d771faf-0c95-401c-9df1-b0d15913c79f)
These labels are separate to the ones for colour information shown on Checkout and in Orders and can be found on the 'Product Copy' settings page.

On this page you can also edit the placeholder text shown on each input.

To hide a label for an input, simply leave it black.

If you would like to change the order of the inputs shown, hide an input altogether or add a new input, please contact the dev team.

## Custom Integrations

Really, these labels can be worked into any product if necessary, by adding inputs to the form representing each field.

The name of each field is as follows:
- `dbc-manufacturer` - manufacturer
- `dbc-model` - model
- `dbc-colour` - colour
- `dbc-colour-code` - colour code
- `dbc-year` - year

An example of adding these custom fields as html to the standard form is as follows
```html
<div class="custom-colour-input-group"> 
  <label for="dbc-colour"><?php echo $colour_label ?></label>
  <div class="custom-colour-input">
    <input id="dbc-colour" type="text" name="dbc-colour">
  </div>
</div>
```

For more complex integrations, please ask for advice as this has not been tested with add to cart functions over ajax at this point.

## Examples

(these may change)

 [Touch up kit](https://chipex.biscuits.build/product/touch-up-kit-custom/)

 [Single Paint](https://chipex.biscuits.build/product/single-paint/)