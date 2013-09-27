#### Create

<pre>
$user=new User;
$user->first_name='Christophe';
$user->last_name='Hurpeau';
$user->status=User::ACTIVE;
// this insert the model in db, set $user->id, and return it because here $user->id is an auto-incremented field.
$user->insert();
// or if you're not sure where your $user come from
$user->insert('first_name,last_name,status')
// or
$user->id=1;
$user->insertIgnore();
// or
$user->replace();
// or
$users=array($user);
User::insertAll($users);
//or
User::insertIgnoreAll($users);
//or
User::replaceAll($users);
</pre>

#### Update

<pre>
$user=User::findOneById(1);
$user->first_name='Christophe';
$user->update();
//or
$user->updateField('first_name','Christophe');
//or
User::updateOneFieldByPk(1,'first_name','Christophe');
//or
User::QUpdateOneField('first_name','Christophe')->byId(1)->limit1();
//or
User::QUpdateOne()->values(array('first_name'=>'Christophe'))->byId(1);
// same as
User::QUpdate()->values(array('first_name'=>'Christophe'))->byId(1)->limit1();
</pre>

#### Update or insert
<pre>
$user->id=1;
$user->updateOrInsert();
</pre>

#### Insert SELECT

<pre>
User::QInsertSelect()[->ignore()]->cols('first_name,last_name')->query(User::QAll()->fields('first_name,last_name')->byId(1)->limit1());
</pre>

#### Load Data

[http://dev.mysql.com/doc/refman/5.0/fr/load-data.html](http://dev.mysql.com/doc/refman/5.0/fr/load-data.html)
<pre>
User::QLoadData()->fileName('/....')->characterSet('latin1')->fieldsTerminatedBy('$')->linesTerminatedBy('\n')->ignoreFirstLine();
</pre>