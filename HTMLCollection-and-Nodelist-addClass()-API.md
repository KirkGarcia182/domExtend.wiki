# HTMLCollection and Nodelist - addClass() API
## addClass()

### Description

Adds a new class or classes to the elements within the collection.

### Syntax

```javascript
collection.addClass(classNames);
```

### Parameters

classNames - A String containing the class or classes you want to add to the element, classes should be separated by a white space

### Return Value

The collection you just manipulated so you can chain these methods.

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

		let collection = $.byClass('menuLink');

		collection.addClass('class1 class2 class3');
		console.log(collection);
		/* Result
			<li><a class='menuLink class1 class2 class3'>Menu 1</a></li>
			<li><a class='menuLink class1 class2 class3'>Menu 2</a></li>
			<li><a class='menuLink class1 class2 class3'>Menu 3</a></li>
		*/
	</script>
</body>
</html>
```