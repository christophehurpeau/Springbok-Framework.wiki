#### Presentation

A controller is the place where actions are executed. A class always end by "Controller".

#### Example

```php
<?php
class SiteController extends Controller{
	/** */
	static function index(){
		render();
	}
}
```


#### Actions

Action are static methods accesible by routes.

An action function must preceded by a comment which can have Annotations.

Most of the protected static methods of the Controller are callable without "self::", wich is added in the enhancing process.

#### Render methods

- render($fileName=null,$folderName=null) : default file name is action name, default folder is controller name => views/Site/index.php
- renderJSON($content,$exit=true)
- renderText($content,$exit=true)
- renderHtml($content,$exit=true)
- renderFile($filepath,$exit=true)
- sendFile($filepath,$filename=NULL,$partial=true,$kbps=0)


#### Interact with view

- set('name','value')
- mset(array('name'=>'value'))
- mset($value1,$value2,...) is equivalent to set('value1',$value1);set('value2',$value2)...
- setForLayout
- setForLayoutAndView


#### Others methods

- uploadedFiles($name,$callback) : callback : function($name,$tmp_name,$size,$type)
- moveUploadedFile($name,$to)
- redirect($to,$entry=null,$exit=true,$forbiddendForAjax=true)
- redirectPermanent($to,$entry=null,$exit=true,$forbiddendForAjax=true)
- redirectLast($toIfNotFound,$entryIfNotFound=null,$exit=true) : use referer

#### Default layout

<pre>
Controller::$defaultLayout='...';
</pre>

#### Class Annotations

- @Check : Checks for all actions, except those which have @NoCheck annotation.
- @Ajax
- @Post
- @Acl

#### Import actions

```
/* @ImportAction('Site','index') */
```
```
/* @ImportAction('admin','Site','index') */
```

- 1st parameter optionnal : entry (default is index)
- 2nd parameter : controller's name
- 3rd parameter : action's name

##### Import actions from core

```
/* @ImportAction('core','Crud','index') */
```

- 1st parameter : "core"
- 2nd parameter : controller's name
- 3rd parameter : action's name

##### Import actions from plugins

```
/* @ImportAction('users','','User','index') */
```

- 1st parameter : plugin key
- 2nd parameter : entry or '' if index
- 3rd parameter : controller's name
- 4th parameter : action's name
