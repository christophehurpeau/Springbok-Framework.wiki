```php
User::truncate();
User::QDeleteAll()->byId(array(1,2));
User::QDeleteOne()->byId(1);
$user=User::findOneById(1);
$user->delete();
```