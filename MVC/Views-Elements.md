### Presentation

Elements are littles views called in views.
Each element has specific variables. 

### Example

**The view :**

    <?php $v=new View('View elements example') ?>
    <div>
    <?php $v->element('helpbox', array("helptext" => "Oh, this text is very helpful.")); ?>
    </div>

**The element : /views/elements/helpbox.php**

    <div class="helpbox">{$helptext}</div>



Class Elements
==================

Class elements are more complex elements. They have a class and one or several views.

### Structure

viewsElements/Post/VPost.php : the class
viewsElements/Post/view.php : a view

### The class

The class extends from _SViewElement_ or _SViewCachedElement_

A class element can return vars used by the view(s).

### The element's views

They are like any other views, but can only access to variables given by the element's class.

### Call an element from a view

	{* Create a new viewElement *}
	<?php $ve=VPost::create($id) ?>
	{* Render the view *}
	{=$ve->render()}

or shorter :

	<? VPost::create($id)->render() ?>


Example : <https://github.com/christophehurpeau/Springbok-Framework-Plugins/tree/master/blog/viewsElements/Post>


