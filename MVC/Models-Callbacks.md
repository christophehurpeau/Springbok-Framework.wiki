### Presentation

Callbacks are overridable methods called when a $model->method() is used like update,delete,insert,insertIgnore,...

<pre>
	protected function beforeSave(){return true;}
	protected function beforeInsert(){return true;}
	protected function beforeUpdate(){return true;}
	protected function beforeDelete(){return true;}
	
	protected function afterSave(){}
	protected function afterInsert(){}
	protected function afterUpdate(){}
	protected function afterDelete(){}
</pre>

beforeSave and afterSave are called both in insert and update case, before the specific method :

<pre>
	protected function _beforeInsert(){
		return $this->beforeSave() && $this->beforeInsert();
	}
</pre>


### Example

```php
<?php
class Category extends SSqlModel{
	// ...
		/** @SqlType('VARCHAR(6)') @NotNull
		 */ $b_rgb,
		/** @SqlType('VARCHAR(6)') @NotNull
		 */ $c_rgb,
	// ...
	
	public function beforeSave(){
		if(!empty($this->b_rgb) && $this->b_rgb[0]==='#') $this->b_rgb=substr($this->b_rgb,1);
		if(!empty($this->c_rgb) && $this->c_rgb[0]==='#') $this->c_rgb=substr($this->c_rgb,1);
		return true;
	}
	
	public function style(){
		return "background:#".$this->b_rgb.";color:#".$this->c_rgb.";";
	}
}
```