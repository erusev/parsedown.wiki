Basic usage:

```php
$markup = Parsedown::instance()->parse($markdown);
```

Old-school:

```php
$Parsedown = new Parsedown();

$markup = $Parsedown->parse($markdown);
```

Options:

```php
$markup = Parsedown::instance()
   ->set_breaks_enabled(true) # enables automatic line breaks.
   ->parse($markdown);
```