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

#### Examples

```
	public function aPage(){
		$this->navigator()->foreachIndexAndMobile(function($n,$entry){
			$n->get(array('/:slug','test-page'),$entry);
			$html=$n->html200();
			$metas=$n->checkMetas();
			$this->equals($metas['title'],'My-Title');
			$this->equals($metas['description'],'My-Description');
			
			$content=$html->find('#page',0)->find('div.variable',0);
			$smallinfo=$content->find('div.smallinfo div');
			$this->equals($smallinfo[0]->plaintext,'something-extraordinary !');
		});
	}

```

```
<?php
class AdminTest extends STest{
	public static $perfect=false;
	
	public function index(){
		$navigator = $this->navigator();
		$navigator->useCookies()->setDefaultEntry('admin')->checkSSL(false);
		
		$navigator->get('/site/logout');
		$navigator->checkRedirect('/');
	}
	
	public function login(){
		$navigator = $this->currentNavigator();
		$navigator->params(array('user[email]'=>'my@email','user[pwd]'=>'myPassword'))->post('/site/login');
		$navigator->checkRedirect('/');
		$navigator->emptyParams();
		
		//checks if auth really worked
		$navigator->get('/');
		$navigator->status200();
	}
}
```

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
