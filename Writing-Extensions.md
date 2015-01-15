### Disable Element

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

This would disable Header elements. That is, both Atx Header and Setext Header elements. You can use the same approach for other elements including inline ones (e.g. to disable Image elements override `inlineImage`.

Note that if you don't want headers you should also disable support for HTML. You can do that by setting the `MarkupEscaped` option to `true`.

### Change Element Markup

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

This would prepend a base path to the `src` of Image elements. You can use the same approach to change the markup of any type of element.

### Add Inline Element

``` php
class Extension extends Parsedown
{
    function __construct()
    {
        $this->InlineTypes['{'] []= 'ColoredText';

        $this->inlineMarkerList .= '{';
    }

    protected function inlineColoredText($excerpt)
    {
        if (preg_match('/^{c:([#\w]\w+)}([^{]+){\/c}/', $excerpt, $matches))
        {
            return array(
                'extent' => strlen($matches[0]),
                'element' => array(
                    'name' => 'span',
                    'text' => $matches[2],
                    'attributes' => array(
                        'style' => 'color: '.$matches[1],
                    ),
                ),
            );
        }
    }
}
```

This adds a ColoredText inline element. The element is described at https://github.com/erusev/parsedown/issues/262. You can use the same approach to add other inline elements.