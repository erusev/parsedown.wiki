Basic usage:

```php
$text = 'Hello **Parsedown**!';

$result = Parsedown::instance()->parse($text);

echo $result; # prints: <p>Hello <strong>Parsedown</strong>!</p>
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