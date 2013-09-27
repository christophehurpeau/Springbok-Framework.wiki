
### Presentation

A layout contains presentation code that wraps around a view or another layout.

### Simple example

```html+php
    <!DOCTYPE html>
    <html>
    	<head>
    		<? HHtml::charset() ?>
    		<title><?php echo h($layout_title) ?></title>
    		<?php HHtml::cssLink(); HHtml::jsLink() ?>
    		<? HHtml::favicon() ?>
    	</head>
    	<body>
    		<div id="container">{=$layout_content}</div>
    	</body>
    </html>
```