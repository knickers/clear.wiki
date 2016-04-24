# lcut

```php
string lcut(string $input, string $cut)
```

Remove `$cut` string from the left side of `$input` string if it matches, otherwise return `$input` unaltered. This is opposed to `ltrim` which only trims 1 character at a time.

```php
$cut = 'big';
echo lcut('bigHello', $cut);
echo lcut('Hello', $cut);
```

```shell
$ Hello
$ Hello
```

# rcut

```php
string rcut(string $input, string $cut)
```

Remove `$cut` string from the right side of `$input` string if it matches, otherwise return `$input` unaltered. This is opposed to `rtrim` which only trims 1 character at a time.

```php
$cut = 'Bob';
echo rcut('HelloBob', $cut);
echo rcut('Hello', $cut);
```

```shell
$ Hello
$ Hello
```

# cut

```php
string cut(string $input, string $cut)
```

Remove `$cut` string from the left and right side of `$input` string if it matches, otherwise return `$input` unaltered. This is opposed to `trim` which only trims 1 character at a time.

```php
$cut = 'big';
echo cut('bigHellobig', $cut);
echo cut('bigHello', $cut);
echo cut('Hellobig', $cut);
echo cut('Hello', $cut);
```

```shell
$ Hello
$ Hello
$ Hello
$ Hello
```

