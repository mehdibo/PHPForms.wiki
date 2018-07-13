# Forms

Documentation for using the `\PHPForms\Form()` class

## `\PHPForms\Form()` methods

  * [__construct](#construct)
  * [addField](#addfield)
  * [getField](#getfield)
  * [getFields](#getfields)
  * [getHTML](#gethtml)

### construct
  * Arguments:
    * `array $fields = []`: An array of fields and their options, check [Fields](#fields-options) for more details.
    * `array $attribs = []`: An array of attributes to use for the form tag. `'attrib_name' => 'value'`

### addField
  * Arguments:
    * `string $name`: Field's name.
    * `array $options`: An array of options, check [Fields](#fields-options) for more details.

Add a new field to the form. If a field with the same name exists it'll be overwritten.

### getField
  * Arguments:
    * `string $name`: Field's name
  * Returns: array|null

Return a field's options or null if none is found.

### getFields
  * Returns: array|null

Return all fields or null if no fields were found.

### getHTML
  * Arguments:
    * `bool $beautify = true`: TRUE to return formatted HTML or FALSE for a minified one
  * Returns: string

Get the form's HTML code. You don't have to use this method to build the HTML code and you will probably use your own as this method is not highly customisable and may not suit your needs.

## Fields options
The fields array you will be passing should look like this:
```php
array(
    'field_name' => [
        'option' => 'value'
     ],
);
```
The `field_name` is the input's name.

Available options are:

  * `label`: The label is used when creating the form's HTML, its value is passed to the `placeholder` attribute.
  * `type`: Valid options are the same as the ones for the `type` attribute plus `textarea`.
  * `rules`: These are the rules used to validate the submitted data, rules are separated by a pipe |. (e.g. 'rule1|rule2|rule3'). If no rules are set the data is marked as valid.
  * `attribs`: Input's attributes, used when creating the form's HTML. The value is an array of `'attribute' => 'value'`