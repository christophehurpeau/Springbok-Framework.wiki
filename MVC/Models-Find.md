Models are found using queries builders by calling a static method in a model.

### Models are found using queries builders by calling a static method in a model.

<pre>
$users=User::findAllByStatus(User::ACTIVE);
/* is equals to */
$users=User::QAll()->byStatus(User::ACTIVE);
/* and equals to */
$users=User::QAll()->where(array('status'=>User::ACTIVE));
</pre>

### Queries builders (for finding models)

There is several queries builder :

- **QFindAll** : SSqlModel::QAll() : return an array of models
- **QFindOne** : SSqlModel::QOne() : return one model or false
- **QFindRows** : SSqlModel::QRows() : return an array of arrays
- **QFindRow** : SSqlModel::QRow() : return one array or false
- **QFindValue** : SSqlModel::QValue() : return a string value or false
- **QFindListAll** : SSqlModel::QListAll() : return an associated array of models
- **QFindList** : SSqlModel::QList() : return a pair key-value array.
- **QFindValues** : SSqlModel::QValues() : return an array of values
- **QExist** : SSqlModel::QExist() : return a boolean
- **QCount** : SSqlModel::QCount() : return an int

### Common methods

#### Fields

* **->field($fieldName)** : juste one field.
* **->noFields()** : no fields.
* **->fields($fields)** : fields separated by ","
* **->setFields($fields)** : array of fields, "$field=>$alias" or "$field".

<pre>
$users=User::QValues()->field('email'); => SELECT `email`
$users=User::QAll()->fields('first_name,last_name'); => SELECT `first_name`,`last_name`
$users=User::QAll()->setFields(array('first_name','last_name',CONCAT(first_name," ",last_name)'=>'fullname')); => SELECT `first_name`,`last_name`,CONCAT(first_name," ",last_name) AS fullname
</pre>

#### Group

<pre>
	->groupBy('id')
	->groupBy('id,name')
	->groupBy(array('id','name'))
</pre>

#### Having

Same as where : ->having($having) and ->addHavingCondition($key,$value)

#### Order

<pre>
	->orderBy('id')
	->orderBy('id,name')
	->orderBy(array('COUNT(table2.id)','name'=>'DESC'))
</pre>