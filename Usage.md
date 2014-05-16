Basic usage:

~~~ php
echo Parsedown::instance()->text('Hello _Parsedown_!'); # would print <p>Hello <em>Parsedown</em>!</p>
~~~

This would also work:

~~~ php
$Parsedown = new Parsedown();

echo $Parsedown->text('Hello _Parsedown_!'); # would print <p>Hello <em>Parsedown</em>!</p>
~~~

Parsing inline elements only (rather than both block-level and inline elements):

~~~ php
echo Parsedown::instance()->line('Hello _Parsedown_!'); # would print Hello <em>Parsedown</em>!
~~~

Using options:

~~~ php
echo Parsedown::instance()
   ->setBreaksEnabled(true) # enables automatic line breaks.
   ->text("1st line \n 2nd line"); # would print <p>1st line <br /> 2nd line</p>
~~~