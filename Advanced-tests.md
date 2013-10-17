All tests are under the "tests" folder. You can put the hierarchy you want.

Tests can be executed in your browser : http://localhost/your/app/path/dev/Dev/tests

They can also be launched from cli : `sCli tests`

Example :

> Index.php

```
<?php
class IndexTest extends STest{
	public function index(){
		$n=$this->navigator();
		
		foreach(array('index','mobile') as $entry){
			$entry==='mobile' ? CHttpClient::userAgentIphone() : CHttpClient::userAgentDefault();
			$n->getReal('/',$entry);
			$html=$n->html200();
		}
	}
}
```

See the api : [STest](http://api.springbok-framework.com/class-STest.html), [TestNavigator](http://api.springbok-framework.com/class-TestNavigator.html)


### Execute tests before git push :

```
#!/bin/sh
git pull && sCli tests && git push
```

### Execute tests on server :

```
#!/bin/sh
if [ $USER != 'www-data' ]; then
        echo "The script must be launch by www-data"
        exit
fi
result = "$(php /var/www/path/to/your/project/cli.php tests --nocolors)"
if [ $? != '0' ]; then
        echo $result | mail -s 'Tests Failed' your@mail
fi
```


You can also use [post-receive hook](http://git-scm.com/book/en/Customizing-Git-Git-Hooks#Server-Side-Hooks) to launch tests on a server. That implies to have a full project on a test environnement.
