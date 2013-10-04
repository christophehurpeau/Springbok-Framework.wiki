### Extends

You can extends functionalities from Models, specially from plugins

```
<?php
/** */
class User extends SSqlModel{
	/* @Extends('users','User') */

	/* Here we want override fields
	 * We make first_name and last_name nullable, in the plugin they aren't
	 * We could also add new fields
	 */
	public
		/** @SqlType('VARCHAR(100)') @Null
		* @MinLength(2)
		*/ $first_name,
		/** @SqlType('VARCHAR(100)') @Null
		* @MinLength(2)
		*/ $last_name;
}
```

`/* @Inherits('users','User') */` is the same than :

```
/* @ImportConsts('users','User') */
/* @ImportTraits('users','User') */
/* @ImportFields('users','User') */
/* @ImportArrayFields('users','User','#') */
/* @ImportFunction('users','User','#') */
```

`Extends` is the same than `Inherits` but also add annotations to the class : ``` /** @TableAlias('u') @Created ... */ ```

### Arguments

1. The first argument is optional and define the plugin key. If not present, the model name is loaded from the application models folder, not from a plugin
2. The second is the model name.
3. The third, only present for `ImportFunction` and `ImportArrayFields` contains the function name or the field name or '#' if you want to import them all, except the ones you redefined in your model.


### Imports

You can import constants : ``` const CONSTNAME=0; ```, with `ImportConsts`

You can import traits : ``` use BNormalized, BSeo; ```, with `ImportTraits`

You can import fields : ``` public /** @SqlType('varchar(100)') */ $fieldName; ```, with `ImportFields`

You can import array fields : ``` public [static] $hasMany = array( 'ModelName2' ); ```, with `ImportArrayFields`

You can import functions : ``` public|private|protected [static] function test(){ return 'Test !'; } ```, with `ImportFunction`