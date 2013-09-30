General Usage
==================

global.js
------------------

First, javascript from global.js file is **always** called. So, you must put your javascript in this file, or include other javascript librairies.


Include js libraries
------------------

In global.js, put the following code :
```js
includeCore('libs/latest');
	
includeCore('springbok.base');
includeCore('springbok.html');
includeCore('springbok.forms');
```

The first line means you want to include the file /path/to/springbok/core/src/includes/js/libs/jquery-latest.js

Next lines means you want to include files from the core of Springbok Framework. Theses files are located in /path/to/springbok/core/src/includes/js/

Note that when you include you shoud specify the name of the file **WiTHOUT the .js** extension

Include a custom Js file
------------------

It is as simple as include core js files ! See the following example :

	include('myFolder/my_custom_js_file');

This will include the file from the path of the current enhanced file's parent directory

Creating functions
------------------
There are two ways to create functions js files.
First, if you wants to make a function that is only used by other js functions. In this case, you can create functions with the classic method :

```js
function helloWorld(){
	alert("Hello World");
}
```

Springbok complies js files, and while compiling, it rename functions to make smaller code. So, your helloWorld function will not be callable in Views.

To create functions you can call in Springbok Views, you have to use the second way to declare this function :

```js
window.helloWorld = function(){
	alert("Hello World !");
}
```

With this method, you can call helloWorld from anywhere, and specificly in Views :

```
<?php
echo HHtml::jsInline('helloWorld();'); 
```





