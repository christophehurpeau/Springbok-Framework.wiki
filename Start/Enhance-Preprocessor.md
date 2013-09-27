
The preprocessor parse the source code and uses comments to build differents versions of the same code. [See source on GitHub](https://github.com/christophehurpeau/Springbok-Framework/blob/master/enhancers/files/Preprocessor.php)

## Directives

### if [elseif ]* [ else] endif

<pre><code>
/*#if DEV*/
the DEV code
/*#else*/
the PROD code
/*#/if*/

/*#if test1*/
when test1 is true
/*#elseif test2*/
when test2 is true
/*#/if*/
</code></pre>

### if !

```php
/*#if ! DEV*/
the PROD code
/*#else*/
the DEV code
/*#/if*/
```

### ifdef, ifndef

```php
/*#ifdef var1*/
if var1 is defined
/*#/if*/

/*#ifndef var2*/
if var2 is not defined
/*#/if*/
```

### value

```php
/*#ifdef blog.title*/
The title blog: /*#val blog.title*/
/*#/if*/
```

### Eval

```php
class Springbok{
	const VERSION=/*#eval time() */0;
}
```

## API

```php
$preprocessor=new Preprocessor('php');
$result=$preprocessor->process(array('DEV'=>true),"/* /*#if DEV*/@Test('test')/*#endif*/ */");
assert($result==='/* @Test('test') */')
```