### Presentation

An annotation is used in the method to simplify validations and security.

### Simple example

<pre>
	/** @ValidParams @Required('post') @Post */
	function edit(Post $post)(){
		
	}
</pre>

This means that this request must be made in "POST", that the param "post" must exists.
"ValidParams" means if the component "CValidation" has errors, then a 404 NotFound is returned. You could also write: 

<pre>
	/** @Required('post') @Post */
	function edit(Post $post)(){
		if(CValidation::hasErrors()) notFound();
	}
</pre>

### Global check

There is a few annotations that doesn't use the CValidation component :

- @Post : check if the request use POST method (CHttpRequest::isPOST())
- @Ajax : check if the request is Ajax (CHttpRequest::isAjax())
- @Check : see <http://api.springbok-framework.com/class-CSecure.html#_checkAccess>
- @Acl : see Acl plugin

These annotations can be put in the class so they can ben applied to all methods.

```php
<?php
/** @Check */
class TestController extends Controller{
	
}
```

### Param validation

For each parameters, you can use [[Components_CValidation|validations annotations]] preceding by the name of the parameter and then ">" : 

<pre>
	/** @ValidParams
	 * post > @Valid
	 * id > @Required
	 * postId > @Required
	 */
	function edit(int $id,int $postId,Post $post)(){
</pre>

Or you can use quick annotations :

- @Required : the parameters specified are required. Ex : @Required('id','postId')
- @Valid : the parameters specified must be valid. Ex : @Valid('post')
- @AllRequired : all the parameters are required

<pre>
	/** @ValidParams @Required('id','postId') @Valid('post')
	 * email > @Email
	 */
	function edit(int $id,int $postId,Post $post,$email)(){
</pre>