Basic usage:

```php
$result = Parsedown::instance()->parse($text);
```

Old-school:

```php
$Parsedown = new Parsedown();

$result = $Parsedown->parse($text);
```

Options:

```php
$result = Parsedown::instance()
   ->set_breaks_enabled(true) # enables automatic line breaks.
   ->parse($text);
```