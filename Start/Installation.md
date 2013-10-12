## Prerequisites

You need: PHP > 5.4 with this extensions: cli,curl,gd,imagick,mcrypt,mysql,sqlite

And: git, sqlite3, pngcrush, optipng, sass, jpegoptim, yaml (re2c libyaml-dev php5-dev pecl)

On Ubuntu : 

    sudo apt-add-repository ppa:christophe-hurpeau/springbok && sudo apt-get update
    sudo apt-get install springbok-php-dev

MongoDB : <http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/>

## Download

    cd /var/www
    mkdir springbok && cd springbok
    mkdir core && cd core/
    git clone https://github.com/christophehurpeau/Springbok-Framework.git src
    cd src ; git submodule init && git submodule update ; cd ..
    ln -s src/enhance_v2.php
    ln -s src/enhance_cli.php
    git clone https://github.com/christophehurpeau/Springbok-Framework-Plugins plugins
    cd ../ && mkdir webmanager && cd webmanager
    git clone https://github.com/christophehurpeau/Springbok-Webmanager.git src
    cd .. && sudo chown -R www-data core webmanager && sudo chmod -R 775 core/ webmanager/
    sudo chown -R $USER core/src webmanager/src


### YAML

    sudo apt-get install re2c libyaml-dev php5-dev pecl
    sudo pecl install yaml
    sudo nano /etc/php5/conf.d/20-yaml.ini

Or use my ppa

    sudo apt-add-repository ppa:christophe-hurpeau/ppa && sudo apt-get update
    sudo apt-get install php-yaml


## Configuration

### Configure apache in developpement

    sudo nano /etc/apache2/sites-available/default

Set `AllowOverride All` instead of `AllowOverride None`

    sudo a2enmod rewrite


### Set the environment for the core

    echo "<?php return 'dev';" > core/env.php

### Configure Webmanager

    cd webmanager && php src/init.php && springbok-chown

### Springbok Core

Go to : <http://localhost/springbok/core/enhance_v2.php>

### Webmanager

Go to : <http://localhost/springbok/webmanager/enhance.php>, les erreurs sont normales !

Then go to http://localhost/springbok/webmanager/dev/

You can now [[create your first project|Start-Webmanager]]