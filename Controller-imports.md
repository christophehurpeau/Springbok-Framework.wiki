#### Import actions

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
