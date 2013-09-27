### _.php

Contains configuration applied to all environments : the project name, the loaded modules, the default language.

```php
<?php return array(
    'project_name'=>'springbok_manuel',
    'projectName'=>'Springbok Manuel',
    'base'=>array('i18n'),
    'availableLangs'=>array('fr'),
);
```
If you don't want translations / internationalization, use 'i18n_' instead of 'i18n'

### _dev.php

The configuration for the _dev_ environnement

```php
<?php return array(
	'db'=>array(
		'default'=>array(
			'type'=>'SQLite', 'file'=>dirname(dirname(__DIR__)).'/webmanager.db',
		),
		'mysql'=>array(
			/*'type'=>'MySQL','host'=>'localhost',*/'dbname'=>'mysql',
			'user'=>'mysql','password'=>'mysql'
		),
	),
	'generate'=>array('default'=>true,'mysql'=>false)
);
```

### _prod.php

```php
<?php return array(
	'db'=>array(
		'default'=>array(
			'type'=>'SQLite', 'file'=>APP.'..../webmanager.db',
		),
		'mysql'=>array(
			/*'type'=>'MySQL','host'=>'localhost',*/'dbname'=>'mysql',
			'user'=>'mysql','password'=>'mysql'
		),
	)
);
```

### enhance.php

```php
<?php return array(
	'base'=>array('i18n'),
	/* set plugins configuration : 
	 * What plugins are used in this project and where are they ?
	 */
	'plugins'=>array(
		'my_plugin'=>array('my/plugin/path','my_plugin'),
		'another_plugin'=>array('my/plugin/path','another_plugin'),
	),
	/* */
	'modelParents'=>array(
		'Searchable'=>array(1=>'Organization'),
		'SearchablesKeyword'=>array(2=>'OrgsActivity'),
	),
	/* Define variables that are used for enhancing process 
	 * They are particularly used in plugins, to enable/disable features depending to your needs
	 * For example, you can add a test (in a comment block) to do something that is specific to your project, like defining a particular function or initializing a constant
	 * /* IF(myVar) *\/ /* do something *\/ /* /IF *\/ 
	 */
	'config'=>array(
		'myVar'=>true, 
		
	)
);
```
