### Presentation

An annotation is used in the method to simplify validations and security.

### Simple example

```
	/** @ValidParams @Required('post') @Post */
	function edit(Post $post)(){
		
	}
```

This means that this request must be made in "POST", that the param "post" must exists.
"ValidParams" means if the component "CValidation" has errors, then a 404 NotFound is returned. You could also write: 

```
	/** @Required('post') @Post */
	function edit(Post $post)(){
		if(CValidation::hasErrors()) notFound();
	}
```

### Global check

There is a few annotations that doesn't use the CValidation component :

- @Post : check if the request use POST method (CHttpRequest::isPOST())
- @Ajax : check if the request is Ajax (CHttpRequest::isAjax())
- @Check : see <http://api.springbok-framework.com/class-CSecure.html#_checkAccess>
- @Acl : see <http://api.springbok-framework.com/class-CAcl.html#_checkAccess>

These annotations can be put in the class so they can ben applied to all methods.

`@Check` and `@Acl` calls the application's classes `ACSecure` and `ACAcl`, by default a empty class (see [plugin base](https://github.com/christophehurpeau/Springbok-Framework-Plugins/tree/master/base/components)). You can redefine their methods to adapt to your needs.

```php
<?php
/** @Check */
class TestController extends Controller{
	
}
```

### Param validation

For each parameters, you can use [validations annotations](http://api.springbok-framework.com/class-CValidation.html) preceding by the name of the parameter and then ">" : 

```
	/** @ValidParams
	 * post > @Valid
	 * id > @Required
	 * postId > @Required
	 */
	function edit(int $id,int $postId,Post $post)(){
```

Or you can use quick annotations :

- @Required : the parameters specified are required. Ex : @Required('id','postId')
- @Valid : the parameters specified must be valid and required. Ex : @Valid('post')
- @AllRequired : all the parameters are required

```
	/** @ValidParams @Required('id','postId') @Valid('post')
	 * email > @Email
	 */
	function edit(int $id,int $postId,Post $post,$email)(){
```

`@Valid('Post')` is the same than 
```
	/** @Required('post')
	 * post > @Valid
	 */
```

### Easily create actions

Springbok can generate 2 simple actions for you :

#### @SimpleAction

```
	/* @SimpleAction('index') */
```
is the same than
```
	/** */
	function index(){
		self::render();
	}
```

#### @SimpleCheckedAction

```
	/* @SimpleCheckedAction('index') */
```
is the same than
```
	/** @Check() */
	function index(){
		self::render();
	}
```

You can also add a second param, which will be used as the param in the @Check validation :

```
	/* @SimpleCheckedAction('index','ACSecureAdmin') */
```
is the same than
```
	/** @Check('ACSecureAdmin') */
	function index(){
		self::render();
	}
```