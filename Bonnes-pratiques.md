### Actions

Toujours penser à valider les paramètres le plus minutieusement possible :

```
/** */
function view($id){
	self::set('post',Post::ById($id)->fetch());
	self::render();
}
```

devrait être :


```
/** @ValidParams @Id */
function view(int $id){
	self::set('post',Post::ById($id)->mustFetch());
	self::render();
}
```

`mustFetch` renvoie une 404 si l'objet n'est pas trouvé.

### web/

Pour les fichiers qui sont inclus uniquement: préfixez-les par `_`, ils ne seront pas compilés ni copiés. Cela est vrai également pour les images qui ne servent que dans les sprites