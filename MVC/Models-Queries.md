#### A simple example

```php
$users=User::QAll()->byStatus(User::ACTIVE)->fetch();
User::QDeleteAll()->byStatus(User::ACTIVE)->execute();
$aUser = User::QOne()->byIdAndStatus($id,User::ACTIVE)->mustFetch(); //return a 404 notFound if the query returns false
```
    
#### Presentation

Query builders are designed to simplify the queries you wanna do. In general, each part of the query corresponds to one or more functions in a query builder.
  
#### Create a builder

Each query builder can be created with a method in the SSqlModel Class :

```
<?php
class SSqlModel implements Iterator{
	/* ... */
	public static function QAll(){return new QFindAll(static::$__className);}
```
  
#### Results

Every query builder has a method execute() which build the query into SQL, call a method in DB class and return the result.

This method is auto-added in the enhance phase, but sometimes it's not what we want :

```
<?php
/** @TableAlias('u') */
class User extends SSqlModel{
	// ...
	
	public static function findAllUser(){
		return self::QAll()->fetch();
		//is the same than
		return self::QAll();
	}
	
	public static function findAllUserByStatus($status=null){
		$query=self::QAll();
		if($status!==null) $query->byStatus($status);
		return $query->fetch();
	}
}
```

When a variable starts with "query", `fetch()` or `execute()` must be called manually.
  
#### Conditions

There is several types of queries, but they all can have conditions. This is the WHERE part of the query, and also the most complex.
  
#### ->where()

The "where" method has one array param. See how we use it :

<pre>
	->where(array('status=2')) => WHERE status=2
	->where(array('status'=>2)) => WHERE `status`=2
	->where(array('a'=>1,'b !='=>2)) => WHERE `a`=1 AND `b`!=2
	->where(array('OR'=>array('a'=>1,'b'=>2))) => WHERE `a`=1 OR `b`=2
	->where(array('AND'=>array('a'=>1,'OR'=>array('c'=>1,'b'=>2)))) => WHERE `a`=1 AND (`c`=1 OR `b`=2)
	->where(array('AND'=>array('a'=>1,'AND'=>array(OR'=>array('c'=>1,'b'=>2),'OR'=>array('d'=>3,'e'=>4))))) => WHERE `a`=1 AND ((`c`=1 OR `b`=2) AND (`d`=3 OR `e`=4))
	
	->where(array('status'=>array(1,2,3))) => WHERE `status` IN (1,2,3)
	->where(array('status LIKE'=>'a')) => WHERE `status` LIKE "a"
	->where(array('status LIKE'=>array('a','b'))) => WHERE `status` LIKE "a" OR `status` LIKE "b"
	->where(array('status'=>true)) => WHERE `status` IS NOT NULL
	->where(array('status'=>false)) => WHERE `status` IS NULL
	->where(array('status'=>null)) => WHERE `status` IS NULL
	->where(array('table2.status'=>null)) => WHERE table2.`status` IS NULL
</pre>
  
#### ->addCondition($key,$value)

Same as where but just add a condition

<pre>
->addCondition('status',2)
</pre>
  
#### ->by()

by{Fields separated by And}($values).

<pre>
	->byStatus(2)
	->byStatusAndName(2,'User')
</pre>
  
#### ->limit($limit,$down=0)

In some queries you can specify a limit.

<pre>
	->limit1() => LIMIT 1
	->limit(10) => LIMIT 10
	->limit(10,4000) => LIMIT 4000,10
</pre>

### Store a query in a variable

If you want to store a query in a variable, for example if you want to build this query step by step, the name of this variable **must begin with 'query'**.

If the variable that does not begin by 'query', Springbok will add automatically an execute() statement, so this variable will contain the result of this query.

Example :
```
<?php
$users = User::QAll()->byStatus(User::ACTIVE)->fetch();
$queryUsers = User::QAll()->byStatus(User::ACTIVE);
debug($users);
debug($queryUsers);
$queryUsers->addCondition('name LIKE','c%');
debug($queryUsers->fetch());
```
