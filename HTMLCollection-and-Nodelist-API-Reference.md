# HTMLCollection and Nodelist API Reference

### Description

These list of API is for manipulating elements within a `HTMLCollection` and `NodeList`.

##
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

##
## append()

### Description

Inserts an element after the last childNode for each of the collection. The inserted element is automatically [cloned](https://developer.mozilla.org/en-US/docs/Web/API/Node/cloneNode) so that all the elements within the collection will each have the inserted element as a part of their childNodes.

### Syntax

```javascript
collection.append(...elements);
```

### Parameters

...elements - accepts an unlimited number of elements and will be appended according to the order within the function call parameters.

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

		let collection = $.qsa('.menuLink');
		let newElement1 = $.ce('div').html('New Element1');
		let newElement2 = $.ce('div').html('New Element2');
		let newElement3 = $.ce('div').html('New Element3');

		collection.append(newElement1, newElement2, newElement3)
		console.log(collection);
		/* Result
			<li>
				<a class='menuLink'>
					Menu 1
					<div>New Element1</div>
					<div>New Element2</div>
					<div>New Element3</div>
				</a>
			</li>
			<li>
				<a class='menuLink'>
					Menu 2
					<div>New Element1</div>
					<div>New Element2</div>
					<div>New Element3</div>
				</a>
			</li>
			<li>
				<a class='menuLink'>
					Menu 3
					<div>New Element1</div>
					<div>New Element2</div>
					<div>New Element3</div>
				</a>
			</li>
		*/
	</script>
</body>
</html>
```

##
## appendTo()

### Description

Inserts each of the elements within the collection after the last childNode of the parentNode.

### Syntax

```javascript
collection.appendTo(node, clone);
```

### Parameters

node - A `Node` where the elements within the collection will be added to

clone **_(Optional)_** - A `Boolean` that will determine whether the appended elements shall be cloned in order to preserve the elements current position. Note: The default value is `false` meaning it will not clone the elements within the collection and thus will **transfer** all the elements within the collection to the new element.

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
			<ul id='menuList1'>
				<li><a class='menuLink'>Menu 1</a></li>
				<li><a class='menuLink'>Menu 2</a></li>
				<li><a class='menuLink'>Menu 3</a></li>
			</ul>
			<ul id="menuList2"></ul>
			<ul id="menuList3"></ul>
		</div>
	</div>
	<script type="text/javascript" src="domExt.js"></script>
	<script type="text/javascript">
		window.$ = document;

		let collection = $.qsa('.menuLink');
		let menuList1 = $.byId('menuList1');
		let menuList2 = $.byId('menuList2');
		let menuList3 = $.byId('menuList3');

		collection.appendTo(menuList2);
		console.log(menuList1);
		/* Result
			<ul id='menuList1'></ul>
		*/

		console.log(menuList2);
		/* Result
			<ul id='menuList1'>
				<li><a class='menuLink'>Menu 1</a></li>
				<li><a class='menuLink'>Menu 2</a></li>
				<li><a class='menuLink'>Menu 3</a></li>
			</ul>
		*/

		collection.appendTo(menuList3, true);
		console.log(menuList2);
		/* Result
			<ul id='menuList2'>
				<li><a class='menuLink'>Menu 1</a></li>
				<li><a class='menuLink'>Menu 2</a></li>
				<li><a class='menuLink'>Menu 3</a></li>
			</ul>
		*/

		console.log(menuList3);
		/* Result
			<ul id='menuList3'>
				<li><a class='menuLink'>Menu 1</a></li>
				<li><a class='menuLink'>Menu 2</a></li>
				<li><a class='menuLink'>Menu 3</a></li>
			</ul>
		*/
	</script>
</body>
</html>
```

##
## attr()

### Description

Sets a single or multiple attributes of the elements within the collection

### Syntax

```javascript
// set a single attribute to the collection
collection.attr(attributeName, attributeValue);

// sets multiple attributes to the collection
collection.attr({
   attributeName1: attributeValue1,
   attributeName2: attributeValue2,
   attributeName3: attributeValue3,
});
```

### Parameters

attributeName - can be a `String` containing the attribute name you want to get or set, or an `Object Literal` containing the attributeName and attributeValue pairs.

attributeValue **_(Optional)_** - a `String` containing the attribute value you want to set if you have passed a String on the attributeName parameter.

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

		let collection = $.qsa('.menuLink');

		// set a single attribute
		collection.attr('title','domExt is awesome!');
		console.log(collection);
		/* Result
			<li><a class='menuLink' title='domExt is awesome!'>Menu 1</a></li>
			<li><a class='menuLink' title='domExt is awesome!'>Menu 2</a></li>
			<li><a class='menuLink' title='domExt is awesome!'>Menu 3</a></li>
		*/

		// set multiple attributes
		collection.attr({
			hidden: '',
			draggable: true,
			dir: 'ltr'
		});
		console.log(collection);
		/* Result
			<li><a class='menuLink' title='domExt is awesome!' hidden draggable='true' dir='ltr'>Menu 1</a></li>
			<li><a class='menuLink' title='domExt is awesome!' hidden draggable='true' dir='ltr'>Menu 2</a></li>
			<li><a class='menuLink' title='domExt is awesome!' hidden draggable='true' dir='ltr'>Menu 3</a></li>
		*/
	</script>
</body>
</html>
```

##
## changeClass()

### Description

Changes a class from all the elements within the collection to a new class.

### Syntax

```javascript
collection.changeClass(from, to)
```

### Parameters

from - A `String` representing the class name within the collection that will be replaced.

to - A `String` representing the class name that will replace the old class name from each elements within the collection.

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
			<ul id='menuList1'>
				<li><a class='menuLink'>Menu 1</a></li>
				<li><a class='menuLink'>Menu 2</a></li>
				<li><a class='menuLink'>Menu 3</a></li>
			</ul>
			<ul id="menuList2"></ul>
			<ul id="menuList3"></ul>
		</div>
	</div>
	<script type="text/javascript" src="domExt.js"></script>
	<script type="text/javascript">
		window.$ = document;

		let collection = $.qsa('.menuLink');
		collection.addClass('class1');
		
		collection.changeClass('class1', 'class2');
		console.log(collection);
		/* Result
			<li><a class='menuLink class2'>Menu 1</a></li>
			<li><a class='menuLink class2'>Menu 2</a></li>
			<li><a class='menuLink class2'>Menu 3</a></li>
		*/

		
	</script>
</body>
</html>
```

