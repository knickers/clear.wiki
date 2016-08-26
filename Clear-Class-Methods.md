[Clear::extract](#clearextract)  
[Clear::model](#clearmodel)  
[Clear::randomString](#clearrandomstring)  
[Clear::redirect](#clearredirect)  
[Clear::template](#cleartemplate)


# Clear::extract

```php
array extract(array $input, array $extract)
```

Returns a new array with only the specified values extracted from the given array. It will also fill in any allowed missing values and throw exceptions for required values. Can be used for validating user input forms.

```php
$model->insert(Clear::extract($_POST, array(
	// key => default value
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

```php
mixed model(string $file [, boolean $return = false])
```

Includes a PHP file that has the name like `$file.model.php` relative to the base directory of the project. The file name can be a relative path to the file. Optionally can return the file name string instead of including the file.

```php
echo Clear::model('clear-sql', true);
echo Clear::model('example/todo/todo', true);
```

```shell
$ /var/www/html/clear-sql.model.php
$ /var/www/html/example/todo/todo.model.php
```

# Clear::randomString

```php
string randomString([int $length = 30])
```

Get a random string from `/dev/urandom`. Possible characters are `a-z` `A-Z` `0-9` `-` `_`.

```php
echo Clear::randomString();
```

```
3uAoOpQKReK_NyIh-MdvUZCaIU3885
```

# Clear::redirect

```php
die redirect(string $URL [, int $code = 303])
```

Redirect the user's browser to the specified relative URL. `/` is the index of the site. Kills the currently executing script with `die();`.

```php
Clear::redirect('/');
Clear::redirect('/example/todo');
Clear::redirect('/new/page', 301);
```

 Code | Status
------|-------
 301  | Moved Permanently
 302  | Found
 303  | See Other (for POST-redirect-GET calls)
 304  | Not Modified
 307  | Temporary Redirect

# Clear::template

```php
mixed template(string $file [, boolean $return = false])
```

Includes a PHP file that has a name like `$file.php` relative to the base directory of the project. The file name can be a relative path to the file. Optionally can return the file name string instead of including the file. It's common in many languages (such as Ruby) to use an underscore prefix (_) to denote template views, but any file can be included through the `template` method.

```php
echo Clear::template('_header', true);
echo Clear::template('example/todo/_view', true);
```

```shell
$ /var/www/html/_header.php
$ /var/www/html/example/todo/_view.php
```
