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