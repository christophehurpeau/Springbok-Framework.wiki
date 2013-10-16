## Source, Developpement, Production

Each application has 3 main folders : src, dev, prod.

The src folder contains the code you write.

The other two contain code "enhanced" by Springbok. In dev, queries are displayed, errors are shown.In prod, errors are logged, and there is no performance loss by testing the current environnement every time.

## The src structure

```text
config/
    _.php : the global configuration
    _dev.php : the configuration for the "dev" environnement
    enhance.php : configuration for the enhance script (entries,includes,...)
    routes.php : the routing file
    routes-langs.php : each word can be translated
controllers/
    SiteController.php : the basic controller
models/
    Post.php : a model
views/
    Site/
        index.php : the view for Site::index
viewsLayouts/
    default.php : a basic layout
web/
    css/ : default css dir
    img/ : default img dir
    js/ : default js dir
```

### Others folders

Usually a app folder contains also :

- "db" : for translations sqlite files, and if needed, application`s db (depreciated)
- "locales" : for translation yml files (usually, for french translations, contains fr.yml, fr_models.yml and fr_plugins.yml if your application use plugins)
- "data" : images and others files uploaded by users
