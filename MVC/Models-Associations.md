### Presentation

Linking models together.

### Relationship Types

- **hasMany** : an user _has many_ posts
- **belongsTo** : an post _belongs to_ an user
- **hasOne** : an user _has one_ profile
- **hasManyThrough** : a post _has many_ tags _through_ post_tags
- **hasOneThrough** : a post _has one_ profile _through_ user (not very useful here)

_hasMany_, _belongsTo_ and _hasOne_ define how the connection between two models can be done ; _hasManyThrough_ and _hasOneThrough_ define how we can connect models through others, using the previous defined relations. 


### Model

```php
<?php
class User extends SSqlModel{
	// ...
	public static $hasMany=array(
		'Post'=>array(
			'modelName'=>'Post', // default is the key
			'foreignKey'=>'id', // the field in THIS model, by default the primary key of this model
			'associationForeignKey'=>'user_id', // the field in THE OTHER model, by default : if ("id"==$pkName || "uuid"==$pkName) return UInflector::singularizeUnderscoredWords($tableName).'_'.$pkName; else return $pkName;
			'dataName'=>'posts', // the pluralized and first-letter-lowercased of the relation model
		),
	);
	public static $belongsTo=array(
		'Group'=>array(
			'modelName'=>'Group',
			'foreignKey'=>'group_id', // default : if ("id"==$pkName || "uuid"==$pkName) return UInflector::singularizeUnderscoredWords($tableName).'_'.$pkName; else return $pkName;
			'associationForeignKey'=>'id', // primary key of the other model
			'dataName'=>'group', // first letter lowercased ot the relation
		),
	);
	public static $hasOne=array(
		'Profile'=>array(
			'modelName'=>'Profile',
			'foreignKey'=>'id', // the primary key of this model
			'associationForeignKey'=>'user_id', // if ("id"==$pkName || "uuid"==$pkName) return UInflector::singularizeUnderscoredWords($tableName).'_'.$pkName; else return $pkName;
		),
	);



	public static $hasManyThrough=array(
		'Group'=>array('joins'=>array('UserGroup'))
	);
}
```


### Configuration

- modelName
- foreignKey
- associationForeignKey
- dataName
- fields : null (all)
- fieldsInModel : false
- isCount : false
- isDistinct : false
- forceJoin : false
- type : QSelect::LEFT

### Queries

Join using associations can be used in any QFind queries.

The method is : with()

```
User::QAll()->with('Profile',array('fields'=>'website'))
//or
User::QAll()->with('Profile','website')
=> SELECT u.*,p.website FROM users u LEFT JOIN profile p ON u.id=p.user_id

Post::QAll()->with('User',array(
	'fields'=>'first_name,last_name',
	'with'=>array(
		'Profile'=>array('fields'=>'website')
	)
));

User::QAll()->with('Post',array('fields'=>false,'isCount'=>true));

// Utilisateur ayant des posts publiés

User::QAll()->with('Post',array('forceJoin'=>true))->where(array('p.status'=>Post::PUBLISHED))->groupBy('id');
//or
User::QAll()->withForce('Post')->where(array('p.status'=>Post::PUBLISHED))->groupBy('id');


// Only one field
User::ById($id)->withField('Profile','website');
```


### hasManyThrough & hasOneThrough

Override fields : use 'withOptions' 

<pre>
$org->findMWith(array(
    'StrsRate'=>array('fields'=>array('id','name'),'withOptions'=>array('StrRate'=>array('fields'=>'rate')))
));
</pre>


### belongsToType

```php
<?php
/** @TableAlias('uh') @TableName('user_history') */
class UserHistory extends SSqlModel{
const CONNECT=00,
CREATE_PROJECT=01, UPDATE_PROJECT=02,
REPOSITORY_NEW_REVISION=10,
ISSUE_NEW=20, ISSUE_CHANGED=21;
public
/** @Pk @AutoIncrement @SqlType('int(10) unsigned') @NotNull
*/ $id,
/** @SqlType('int(10) unsigned') @NotNull
* @ForeignKey('User','id')
*/ $user_id,
/** @SqlType('tinyint(2) unsigned') @NotNull
* @Index
*/ $type,
/** @SqlType('datetime') @NotNull
*/ $created,
/** @SqlType('int(10) unsigned') @Null @Default(NULL)
*/ $rel_id;
public static $belongsToType=array(
'type'=>array(
'dataName'=>'details',
'types'=>array(
10=>'RepositoryRevision',
20=>'Issue', 21=>'Issue',
),
'relations'=>array(
'RepositoryRevision'=>array('with'=>array('Project'=>array('fields'=>'id,name'))),
'Issue'=>array('with'=>array('Project'=>array('fields'=>'id,name')))
)
)
);
```