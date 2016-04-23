

# Clear::defaults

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

 Name          | Description
---------------|------------
 NOTSET        | Skip the value if it's missing or empty.
 OPTIONAL      | Skip the value if it's missing.
 REQUIRED      | Throw an exception if the value is missing or empty,
 ALLOWED_EMPTY | Throw an exception if the value is missing.

# Clear::model

Function Signature: `Clear::model(string $file, boolean $return=false): mixed`

Includes a PHP file that has the name like `$file.model.php` relative to the base directory of the project. The file name can be a relative path to the file. Optionally can return the file name string instead of including the file.

```php
echo Clear::model('clear-sql', true);
echo Clear::model('example/todo/todo', true);
```

```shell
$ /var/www/html/clear-sql.model.php
$ /var/www/html/example/todo/todo.model.php
```
