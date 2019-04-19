# Main API Reference

## Description

This is API reference for manipulating the DOM
##
## addClass()

### Description

adds a new class or classes to the element.

### Syntax

```javascript

   addClass(classes);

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
				<ul>
					<li><a href="">Menu 1</a></li>
					<li><a href="">Menu 2</a></li>
					<li><a href="">Menu 3</a></li>
				</ul>
			</div>
		</div>
		<script type="text/javascript" src="domExt.js"></script>
		<script type="text/javascript">
			window.$ = document;

			let app = $.byId('app');
			app.addClass('class1 class2 class3');
			console.log(app); // result would be <div id='app' class='class1 class2 class3'>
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

   appendTo(node);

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
				<ul>
					<li><a href="">Menu 1</a></li>
					<li><a href="">Menu 2</a></li>
					<li><a href="">Menu 3</a></li>
				</ul>
			</div>
		</div>
		<script type="text/javascript" src="domExt.js"></script>
		<script type="text/javascript">
			window.$ = document;

			let menus = $.qs('.menus ul');
			let menuLi = $.ce('li').appendTo(menus);
			let menuLink = $.ce('a').html('Menu 4').appendTo(menuLi);
			
			console.log(menus);
			/* Result
				<div class="menus">
					<ul>
						<li><a href="">Menu 1</a></li>
						<li><a href="">Menu 2</a></li>
						<li><a href="">Menu 3</a></li>
						<li><a href="">Menu 4</a></li>
					</ul>
				</div>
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

   let element = $.ce('div');

   // set a single attribute
   element.attr('title','Element Title Here');

   // set multiple attributes
   element.attr({
      title: 'new title',
      class: 'class1 class2 class3',
      disabled: true
   });

   // get attribute value
   let attrValue = element.attr('class');

```

### Parameters

First parameter can be a `String` containing the attribute name you want to get or set, or an `Object Literal` containing the attributeName and attributeValue pairs.

Second parameter is a `String` containing the attribute value you want to set if you have passed a `String` on the first parameter. It is **Optional** if you just want to get the attribute value, or you passed an `Object Literal` in the first parameter to set multiple attributes

### Return Value

The element you just manipulated so you can chain these methods.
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