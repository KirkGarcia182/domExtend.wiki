# Main API Reference

## Description

This is API reference for manipulating the DOM
##
## addClass()

### Description

adds a new class or classes to the element.

### Syntax

```javascript

   element.addClass(classes);

```

### Parameters

classes - A `String` containing the class or classes you want to add to the element, classes should be separated by a white space

### Return Value

The element you just manipulated so you can chain these methods.

## Example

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

		let app = $.byId('app');
		app.addClass('class1 class2 class3');
		console.log(app); 
		/* Result 
			<div id='app' class='class1 class2 class3'>
		*/
	</script>
</body>
</html>
```

##
## appendTo()

### Description

Inserts the element after the last childNode of the parentElement

### Syntax

```javascript

   element.appendTo(node);

```

### Parameters

node - A `Node` where the current element will be added to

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
		let menuLink = $.ce('a').html('Menu 4').appendTo(menuLi);
		console.log(menuList); 
		/* Result 
			<ul id='menuList'>
				<li><a>Menu 1</a></li>
				<li><a>Menu 2</a></li>
				<li><a>Menu 3</a></li>
				<li><a>Menu 4</a></li>
			</ul>
		*/
	</script>
</body>
</html>
```

##
## attr()

### Description

This method can set and get element attributes

### Syntax

```javascript
   // get the attribute value of the element
   element.attr(attributeName);

   // set a single attribute to an element
   element.attr(attributeName, attributeValue);

   // set multiple attributes to an element
   element.attr({
      attributeName1: attributeValue1,
      attributeName2: attributeValue2,
      attributeName3: attributeValue3,
   });
```

### Parameters

attributeName - can be a `String` containing the attribute name you want to get or set, or an `Object Literal` containing the attributeName and attributeValue pairs.

attributeValue (Optional) - a `String` containing the attribute value you want to set if you have passed a `String` on the attributeName parameter.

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

		let app = $.byId('app');
		// set a single attribute to the element
		app.attr('title','domExt is awesome!');
		console.log(app); 
		/* Result 
			<div id='app' title='domExt is awesome!'>
		*/

		// set multiple attributes to the element
		app.attr({
			title: 'domExt is the best!',
			style: 'color: lime',
			class: 'class1'
		});

		console.log(app); 
		/* Result 
			<div id='app' title='domExt is the best!' style='color: lime' class='class1'>
		*/

		// get element attribute
		let title = app.attr('title');
		console.log(title);
		/* Result 
			domExt is the best!
		*/
	</script>
</body>
</html>
```

##
## byClass()

### Description

Is a shortcut to [getElementsByClassName()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getElementsByClassName). But instead of returning a `HTMLCollection` it will return an array, the reason for this is because this project also extends the Array Prototype to manipulate multiple DOM Elements.

### Syntax

```javascript

   let element = $.byId('menus');
   element.byClass('menu-buttons');

```

## qsa()

### Description

Is a shortcut to [querySelectorAll()](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelectorAll). But instead of returning a `NodeList` it will return an array, the reason for this is because this project also extends the Array Prototype to manipulate multiple DOM Elements.

## qs(selector)

### Description

Is a shortcut to [querySelector()](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelector).