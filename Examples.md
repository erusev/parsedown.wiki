Basic usage:

```php
$Parsedown = new Parsedown();

$markup = $Parsedown->parse($markdown);
```

Using the ::instance() method.

```php
$markup = Parsedown::instance()->parse($markdown);
```

Options:

```php
$markup = Parsedown::instance()
   ->set_breaks_enabled(true) # enables automatic line breaks.
   ->parse($markdown);
```