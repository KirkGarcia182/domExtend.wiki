## shadow()

### Description

Is a shortcut to [attachShadow()](https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow).

### Syntax

```javascript
element.shadow(shadowRootInit);
```

### Example

```html
<!DOCTYPE html>
<html>
<head>
	<title>domExt Examples</title>
</head>
<body>
	<div id="app">
		<div class="menus">
			<ul id='menuList'>
				<li><a class='menuLink'>Menu 1</a></li>
				<li><a class='menuLink'>Menu 2</a></li>
				<li><a class='menuLink'>Menu 3</a></li>
			</ul>
		</div>
	</div>
	<script type="text/javascript" src="domExt.js"></script>
	<script type="text/javascript">
		window.$ = document;

		let app = $.byId('app');
		let shadowReference = app.shadow({mode: open});

		console.log(shadowReference);
		/* Result
			#shadow-root (open)
		*/
	</script>
</body>
</html>
```