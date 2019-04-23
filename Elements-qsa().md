## qsa()

### Description

Is a shortcut to [querySelectorAll()](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelectorAll).

### Syntax
```javascript
element.qsa(selector);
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
		let menuLinks = app.qsa('.menuLink');
		console.log(menuLinks);
		/* Result
			NodeList(3) [a.menuLink, a.menuLink, a.menuLink]
		*/
	</script>
</body>
</html>
```