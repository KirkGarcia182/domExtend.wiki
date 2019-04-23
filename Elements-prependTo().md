## prependTo()

### Description

Inserts the element to the first childNode of a parent element.

### Syntax

```javascript
element.prependTo(node);
```

### Parameters

node - A `Node` where the current element will be inserted as the first child of.

### Return Value

The element you just manipulated so you can chain these methods.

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
				<li><a>Menu 1</a></li>
				<li><a>Menu 2</a></li>
				<li><a>Menu 3</a></li>
			</ul>
		</div>
	</div>
	<script type="text/javascript" src="domExt.js"></script>
	<script type="text/javascript">
		window.$ = document;

		let menuList = $.byId('menuList');
		let menuLi = $.ce('li');
		let menuLink = $.ce('a').html('Menu 4').prependTo(menuLi);
		console.log(menuList); 
		/* Result 
			<ul id='menuList'>
				<li><a>Menu 4</a></li>
				<li><a>Menu 1</a></li>
				<li><a>Menu 2</a></li>
				<li><a>Menu 3</a></li>
			</ul>
		*/
	</script>
</body>
</html>
```