Plugin Searchable
==================

### Config

> config/enhance.php

```
<?php return array(
	'plugins'=>array(
		'searchable'=>array('SpringbokCore','searchable'),
	),

	'modelParents'=>array(
		'Searchable'=>array(0=>'Post',5=>'Page',6=>'CmsHardCodedPage'),
		'SearchablesKeyword'=>array(0=>'PostsTag',1=>'PostsCategory'),
	),
);
```

`modelsParents` contains all the child of a model (see [[BParent and BChild|Behaviors-BParent-BChild]])