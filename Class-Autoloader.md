Il n'y a qu'un seul autoloader dans Springbok. Si vous désirez inclure des classes ou functions qui ne suivent pas les conventions, utilisez `include` ou `include_once`.

Parlons tout d'abord de l'exception : les Controlleurs ne sont pas chargés par l'autoloader mais par les routes, ils ne respectent donc pas les conventions.

L'autoloader (`__autoload($className)`) utilise [Springbok::_findPath](http://api.springbok-framework.com/class-Springbok.html#__findPath).

Toutes les classes de l'application doivent commencer par `A`, sauf les modèles (et les controlleurs). Est considéré comme un modèle toute classe qui n'a pas pour deuxième charactère une majuscule : P**o**st, C**o**mment, T**a**g. Vous ne pouvez ainsi pas nommer un modèle HPost.

Les classes du cores (qui ne commencent pas par `A`) sont préfixées par une majuscule:
- `C` pour les composants (dossier `components`) : CHttpRequest, CValidation
- `H` pour les helpers (dossier `helpers`) : HHtml, HElement
- `Q` pour les requêtes (dossier `db/queries`) : QFindAll, QFindOne
- `U` pour les utilitaires (dossier `utils`) : UString, UDate
- `B` pour les "comportements", traits pour les modèles (dossier `behaviors`)
- `T` pour les transformeurs de tableaux en un autre format de données (dossier `transformers`) : THtml, TXls, TCsv


Les classes de l'application fonctionnent sous le même modèle: ACValidation, AHSearch, ... mais leur nommage du fichier ne doit pas contenir ce préfix : `ACValidation` sera donc dans `components/CValidation.php`

Cependant, si la classe n'a pas pour 3ème lettre une majuscule elle doit alors se trouver dans le dossier `libs` : AConfig


