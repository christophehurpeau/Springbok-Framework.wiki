### Import actions

```
/* @ImportAction('Site','index') */
```
```
/* @ImportAction('admin','Site','index') */
```

- 1st parameter optionnal : entry (default is index)
- 2nd parameter : controller's name
- 3rd parameter : action's name

##### Import actions from core

```
/* @ImportAction('core','Crud','index') */
```

- 1st parameter : "core"
- 2nd parameter : controller's name
- 3rd parameter : action's name

##### Import actions from plugins

```
/* @ImportAction('users','','User','index') */
```

- 1st parameter : plugin key
- 2nd parameter : entry or '' if index
- 3rd parameter : controller's name
- 4th parameter : action's name


### Import Functions

Same arguments as import actions :

```
/* @ImportFunction('Site','_myFunction') */
```
```
/* @ImportFunction('admin','Site','myFunction') */
```
```
/* @ImportFunction('users','','User','myFunction') */
```

You can also import all non-redefined functions with `#` :

```
/* @ImportFunction('admin','Site','#') */
```