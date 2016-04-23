# Clear Class Methods

## Clear::defaults

Function Signature: `Clear::defaults(array $input, array $defaults): array`

Returns a new array with only the specified values extracted from the given array. It will also fill in any allowed missing values and throw exceptions for required values. Can be used for validating user input forms.

```php
$model->insert(Clear::defaults($_POST, array(
	'name' => Clear::REQUIRED,
	'date' => Clear::NOTSET,
	'notes' => '',
)));
```

#### Constants

 Name         | Description
--------------|------------
NOTSET        | Skip the value if it's missing or empty.
OPTIONAL      | Skip the value if it's missing.
REQUIRED      | Throw an exception if the value is missing or empty,
ALLOWED_EMPTY | Throw an exception if the value is missing.