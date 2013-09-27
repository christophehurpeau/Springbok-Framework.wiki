##### Inspired

by http://www.dartlang.org/articles/style-guide/

##### How to read this

This guide is broken into a couple of sections roughly working from the macro scale down to the micro. Sections contain a list of guidelines. Each one starts with one of four words:

DO guidelines describe practices that should always be followed. There will almost never be a valid reason to stray from them.

DON’T guidelines are the converse: things that are almost never a good idea. You’ll note there are few of these here. Guidelines like these in other languages help to avoid the pitfalls that appear over time. Dart is new enough that we can just fix those pitfalls directly instead of putting up ropes around them.

PREFER guidelines are practices that you should follow. However, there may be circumstances where it makes sense to do otherwise. Just make sure you understand the full implications of ignoring the guideline when you do.

AVOID guidelines are the dual to “prefer”: stuff you shouldn’t do but where there may be good reasons to on rare occasions.



###### Whitespace, new lines

DON’T use spaces.
Using tab for formatting ensures the code looks the same in everyone’s editor.

DON’T place the operator on the preceding line in a multi-line expression.

<pre>
if (isDeepFried
    || (hasPieCrust && !vegan)
    || containsBacon) {
  print('Bob likes it.');
}
</pre>



DO place the opening curly brace ({) on the same line as what it follows.#

<pre>
class Foo {
  function method() {
    if (true) {
      // ...
    } else {
      // ...
    }
  }
}
</pre>

AVOID use curly braces for one instruction
<pre>
if (true) ok();
else notok();
</pre>

Short if statements with no else clause that fit on one line must omit the braces.
<pre>
if (true) ok();
</pre>

<pre>
if (true)
  $var1=ok1() && ok2() && ok3() && ok4() && ok5() && ok6();
else
  $var1=notok1() && notok2() && notok3() && notok4() && notok5();
</pre>


PREFER use only one line when possible
```php
if (true){ ok(); ok2(); }
else notok();


if (true)
  { ok1(); ok2(); ok3(); ok4(); ok5(); ok6(); }
else
  { notok1(); notok2(); notok3(); notok4(); notok5(); }
```




###### var names

use camel-cased var names :
$aVariableName

with **one** exception : SQL models :
```php
class User{
  public $first_name,$last_name;
}
```