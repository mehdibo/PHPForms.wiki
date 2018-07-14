The `\PHPForms\Validator()` class is used to validate data.

## Content

  * [Methods](#phpformsvalidator-methods)


## `\PHPForms\Validator()` methods

  * [__construct](#construct)
  * [addField](#addfield)
  * [getField](#getfield)
  * [getFields](#getfields)
  * [getHTML](#gethtml)

### construct
  * Arguments:
    * `\PHPForms\Form $form`: The [`Form`](https://github.com/mehdibo/PHPForms/wiki/Forms) object.
    * `array $data`: Data to be validated, you will usually want to pass the `$_POST` array here.
    * `\PHPForms\Validation $validations`: This should be a class that extends the abstract `Validation` class, it must contain all the rules used by the Form. [You can pass the `\PHPForms\Validations()` class that already comes with PHPForms or make your own](https://github.com/mehdibo/PHPForms/wiki/Validations).

### isValid
  * Returns: bool

Check if the passed data is valid, returns TRUE if valid or FALSE otherwise.

### getValidData
  * Returns: array

Returns an array of data that passed the validation rules, this method must be called after calling [`isValid()`](#isvalid)

### getErrors
  * Returns: array

Returns an array of validation errors, this method must be called after calling [`isValid()`](#isvalid)