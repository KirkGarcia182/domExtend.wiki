## clone()

### Description

Is a shortcut to [cloneNode()](https://developer.mozilla.org/en-US/docs/Web/API/Node/cloneNode).

### Syntax

```javascript
element.clone([deep]);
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

		let firstMenuLink = $.qs('.menuLink');
		let clonedLink = firstMenuLink.clone();
		console.log(clonedLink);
		/* Result
			<a class='menuLink'>Menu 1</a>
		*/
	</script>
</body>
</html>
```