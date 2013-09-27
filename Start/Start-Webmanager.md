## Create a default workspace

Go to : <http://localhost/springbok/webmanager/dev/>, select `Workspaces` and add a new workspace with name `default`, path `/var/www/` and dbname `default`. Then, select it by clicking on the line.

## Create a new project

Click on `Add a new project` then give it a name and set the path after the workspace's path without the final "/": /var/www/2011/myNewProject

The directory must be writable by www-data. Webmanager will create for you the basic structure.

You can now change the permissions using the script `springbok-php-chown` and add the src folder to your favorite IDE.

Then select the project and click on `Transform` : the `dev` and `prod` folders appears and you can execute in your browser ! 


## Deployments and Servers : use daemons

<http://www.cyberciti.biz/faq/linux-unix-reuse-openssh-connection/>

    cd /var/www/
    mkdir .ssh
    cd .ssh
    echo "host *
        controlmaster auto
        controlpath /tmp/ssh-%r@%h:%p" > config
    sudo chown -R www-data .
    sudo chmod -R 600 .