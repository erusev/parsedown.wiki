Usage Examples (Preview)

Basic usage:

~~~ php
$text = 'Hello *Parsedown*!';

echo Parsedown::instance()->parse($text); # would print <p>Hello <em>Parsedown</em>!</p>
~~~

Using the constructor:

~~~ php
$text = 'Hello *Parsedown*!';

$Parsedown = new Parsedown();

echo $Parsedown->parse($text); # would print <p>Hello <em>Parsedown</em>!</p>
~~~

Using options:

~~~ php
$text = "1st line \n 2nd line";

echo Parsedown::instance()
   ->set_breaks_enabled(true) # enables automatic line breaks.
   ->parse($text); # would print <p>1st line <br /> 2nd line</p>
~~~