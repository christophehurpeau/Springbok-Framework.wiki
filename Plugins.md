Plugins
==================

Plugins allow integrating functionalities into several projects without having to write the same code each times. Springbok contains some : <https://github.com/christophehurpeau/Springbok-Framework-Plugins>

The structure of a plugin is the same as the project. Plugins are merged into the project during enhance process, so in production everything is in the project.

#### Presentation of Springbok plugins

- [base](https://github.com/christophehurpeau/Springbok-Framework-Plugins/blob/master/base) : included in ALL projects.
- [searchable](https://github.com/christophehurpeau/Springbok-Framework-Plugins/blob/master/searchable) : a powerfull system with models and components allowing you to search among multiple things, with keywords. This can be used without the search ability.
- [blog](https://github.com/christophehurpeau/Springbok-Framework-Plugins/blob/master/blog) : a simple blog integration, extensible. Dependencies : searchable, seo
- [cms](https://github.com/christophehurpeau/Springbok-Framework-Plugins/blob/master/cms) : a simple CMS integration, extensible. Dependencies : searchable, seo, files
- [acl](https://github.com/christophehurpeau/Springbok-Framework-Plugins/blob/master/acl) : Access control list system, with management of the permissions in entry index
- acl-admin : Access control list system, with management of the permissions in entry admin
- [files](https://github.com/christophehurpeau/Springbok-Framework-Plugins/blob/master/files) : File library
- [users](https://github.com/christophehurpeau/Springbok-Framework-Plugins/blob/master/users) : a complete user system  
- [contactForm](https://github.com/christophehurpeau/Springbok-Framework-Plugins/blob/master/contactForm) : a simple contact form  



#### How to include a plugin

> config/enhance.php

```
<?php
return array(
	'plugins'=>array(
		// A Springbok Plugin : users
		'users'=>array('SpringbokCore','users'),
		
		// A local plugin, from the plugins directory key "myplugins/2013", under the directory "local".
		// This key is defined per environnement (see below) and could be anything.
		'local'=>array('myplugins/2013','local'),
	)
);
```


> config/_dev.php

```
<?php
return array(
	// Only for locals plugins
	'pluginsPaths'=>array(
		'myplugins/2013'=>'/home/christophe/Travail/2013/plugins/',
	)
);
```

#### How a plugin is merged into the app

The enhance process first compile the app. Then each plugins is compiled in the app if the file doesn't exists already in the app (overrided). The exception is for config, plugin's config files are merged into the app's.

If you need to override a plugin's model or controller or any other file in another plugin, you must place it before this plugin. The priority order is from the first to the last one.

#### Dependencies

A plugin can have dependencies of others plugins. This file is located under the config directory :

> config/dependencies.php

```
<?php return array(
	'searchable'=>array('SpringbokCore','searchable'),
	'seo'=>array('SpringbokCore','seo'),
	'connectedSite'=>array('SpringbokCore','connectedSite'),
);
```