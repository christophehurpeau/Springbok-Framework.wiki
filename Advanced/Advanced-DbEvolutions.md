
This part is about **manual** db evolutions. Models are updated when there are changed by the schema processor, but sometimes we want to execute specific SQL to update a field or create a new table with data in another table before deleting a field in it.

### How to create them

In each application the folder "dbEvolutions" contains one file per evolution.

The format of this file is : "YYYY-MM-DD.sql" or "YYYY-MM-DD HH:mm:ss.sql". The date is important because the schema processor applies the dbEvolutions files ordered by time.

The file "Versions.php" contains a list of every dbEvolutions files without their extension, separated by a new line. A file in the dbEvolution folder is not applied if his name is not in "Versions.php". Event if the extension of the file is .php, this must be just text and php is not processed.

### How does it work

An application always keep the date of the database's version in the file "currentDbVersion". When the schema processor is launched, it checks it there is dbEvolutions to apply before changing the database using models descriptions.

### What is in a dbEvolution file

A file contains queries or cli to apply to a database defined in the config.

Example : Plugin cms : _2013-05-14.sql_
<pre>
default=>
CREATE TABLE IF NOT EXISTS `slug_redirects` (  `model_name` varchar(100) NOT NULL,  `old_slug` varchar(100) NOT NULL,  `new_slug` varchar(100) NOT NULL,  `direct` char(0) DEFAULT '',  `created` datetime NOT NULL,  PRIMARY KEY (`model_name`,`old_slug`,`new_slug`)) ENGINE=InnoDB DEFAULT CHARSET=utf8;
INSERT INTO slug_redirects (model_name,old_slug,new_slug,direct,created) SELECT "Page",old_slug,new_slug,direct,created FROM page_slug_redirects;
=>END
</pre>

##### Syntax

###### The easiest syntax :

<pre>[dbname]=>SQL...\n</pre>

###### The multiline syntax :

<pre>[dbname]=>
SQL...;
SQL...;
=>END\n</pre>

###### Comments

<pre># a comment</pre>

##### Cli

You can launch cli in dbEvolutions files by using the syntax ```cli=>path/to/cli``` but keep in mind that the dbEvolution is applied when the project is stop during the deployment (so a too long cli will keep your site in maintenance a long time) and that models are not yet re-processed so they contains the old schema. Path is after cli/ and without .php (and without suffix Cli for a class) like you'd do it with _sCli_