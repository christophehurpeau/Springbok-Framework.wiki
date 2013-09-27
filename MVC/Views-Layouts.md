### Presentation

A layout contains presentation code that wraps around a view or another layout.

### Simple example

```html+php
    <? HHtml::doctype() ?>
    <html>
    	<head>
    		<? HHtml::metaCharset() ?>
		<?php
			HHead::title($layout_title);
			HHead::linkCssAndJs();
			HHead::favicon();
			HHead::display();
			HMeta::displayCanonical();
		?>
	</head>
    	</head>
    	<body>
    		<div id="container">{=$layout_content}</div>
    	</body>
    </html>
```