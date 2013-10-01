Each model represent a database table. If your schema is generated (see the config), your tables will be created and modified for you and you won't have to worry about it, unlike most of frameworks which do the opposite.

```php
<?php
/** @TableAlias('u') @Created @Updated */
class User extends SSqlModel{
	const BANISHED=0,ACTIVE=1,ADMIN=9;
	
	public 
		/** @Pk @AutoIncrement @SqlType('int(10) unsigned') @NotNull
		*/ $id,
		/** @SqlType('varchar(150)') @NotNull
		*/ $first_name,
		/** @SqlType('varchar(150)') @NotNull
		*/ $last_name,
		/** @SqlType('varchar(40)') @NotNull
		*/ $pwd,
		/** @SqlType('varchar(100)') @NotNull
		* @Email
		*/ $email,
		/** @SqlType('tinyint(1) unsigned') @Default(1) @NotNull
		* @Enum(array(0=>'Banished',1=>'Active',2=>'Admin'))
		*/ $status;
```


### Annotations

Springbok uses annotations in comments allowing the code to stay valid in your IDE.

#### Class annotations

- @TableAlias('[alias]') : **Required**, should be unique, used when the model is joined to others in queries.
- @TableName('[name]') : the name of the table in the database schema. By default the undescored and pluralised name of the models. Here, it is "users".
- @Db('[name]') : the name of the db, by default is "default".
- @Generate('[name]') : the name of the generate configuration, by default is "default".
- @Index('[fieldname'],'[otherfieldname]',...) : an index on the table
- @IndexUnique('[fieldname'],'[otherfieldname]',...) : an unique index on the table
- @DisplayField('[fieldname']) : field used in Model::findListName()
- @CreatedField('[name]') : field where the date of the row`s creation is keeped. Look for: 'created','cdate','date_add'. Can be 'date' or 'datetime'. The field must be @NotNull
- @UpdatedField('[name]') : field where the date of the row`s last modification is keeped. Look for: 'updated','modified','udate','mdate','date_modified','date_updated','date_upd'. Can be 'date' or 'datetime'. The field must be @NotNull
- @Created, @Updated : add a field "created"/"updated"
- @Parent
- @Child('[modelName]','[defaultFields (optional)]')

#### Fields

- @Pk : the field is one of the primary keys
- @AutoIncrement
- @Boolean / @BooleanInt : field of type char(0) / tinyint(1) unsigned, and create a function :"is[camelizedFieldName]" (ex: $visible : isVisible(), $in_list : isInList())
- @Price('[precision],[scale]') : type price. (<http://dev.mysql.com/doc/refman/5.1/en/fixed-point-types.html>)
- @SqlType('[type]') : the type of the field. Required (except for Boolean, BooleanInt, Price and Datetime field)
- @Null or @NotNull : the field is or is not nullable
- @Default([value]) : the default value. If the field is boolean : can just be (true) or (false). Default is false.
- @Comment('[comment]') : comment for the field
- @Index : have an index
- @Unique : have an unique index
- @ForeignKey('[ModelName]','[fieldName]','onDeleted'=>'RESTRICT|CASCADE|SET NULL|NO ACTION','onUpdate'=>'RESTRICT|CASCADE|SET NULL|NO ACTION') : a Db Foreign Key (http://dev.mysql.com/doc/refman/5.1/en/innodb-foreign-key-constraints.html)
- @Enum([value]=>[value]) : an array defining corresponding values. Used by [CModelTable](http://api.springbok-framework.com/class-CModelTable.html) and [HElementForm](http://api.springbok-framework.com/class-HElementForm.html).

The @Email annotation is for the component [CValidation](http://api.springbok-framework.com/class-CValidation.html).