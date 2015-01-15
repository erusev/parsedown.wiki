Elements in Markdown can be divided into 2 groups:

- Block (e.g. List, Header, Table, etc.)
- Inline (e.g. Link, Image, Emphasis, etc.)

## Disable Element:

``` php
class Extension extends Parsedown
{
    protected function blockHeader($Line)
    {
        return;
    }

    protected function blockSetextHeader($Line)
    {
        return;
    }
}
```

This would disable Header elements. The example overrides 2 methods because there are 2 kinds of Header elements. You can use the same approach for inline elements (e.g. to disable Image elements override `inlineImage`.

Note that if you don't want headers you should also disable support for HTML. You can do that by setting the `MarkupEscaped` option to `true`.

## Change Element Markup

``` php
class Extension extends Parsedown
{
    private $baseImagePath = 'http://cdn.example.com/';

    protected function inlineImage($excerpt)
    {
        $Image = parent::inlineImage($excerpt);

        $Image['element']['attributes']['src'] = $this->baseImagePath . $Image['element']['attributes']['src'];

        return $Image;
    }
}
```

This would prepend a base path to the `src` of Image elements.