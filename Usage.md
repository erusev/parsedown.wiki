Basic usage:

~~~ php
echo Parsedown::instance()->text('Hello _Parsedown_!'); # would print <p>Hello <em>Parsedown</em>!</p>
~~~

This would also work:

~~~ php
$Parsedown = new Parsedown();

echo $Parsedown->text('Hello _Parsedown_!'); # would print <p>Hello <em>Parsedown</em>!</p>
~~~

Parsing only inline elements (instead of both block-level and inline elements):

~~~ php
echo Parsedown::instance()->line('Hello _Parsedown_!'); # would print Hello <em>Parsedown</em>!
~~~

Using options:

~~~ php
echo Parsedown::instance()
   ->setBreaksEnabled(true) # enables automatic line breaks.
   ->text("1st line \n 2nd line"); # would print <p>1st line <br /> 2nd line</p>
~~~

~~~ php
echo Parsedown::instance()
   ->setNoMarkup(true) # Disallows (escapes) HTML in Markdown
   ->text("<div><strong>*Some text*</strong></div>");

# Output:
# <p>&lt;div>&lt;strong><em>Some text</em>&lts;/strong>&lt;/div></p>
~~~