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

attributeValue **_(Optional)_** - a `String` containing the attribute value you want to set if you have passed a `String` on the attributeName parameter.

### Return Value

If you're getting the element's attribute, then it will return the value of the element's attribute.

If you're setting the element's attribute then it will return element you just manipulated so you can chain these methods.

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

Is a shortcut to [getElementsByClassName()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getElementsByClassName).

### Syntax

```javascript
element.byClass(className);
```

### Examples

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
		let menuLinks = app.byClass('menuLink');
		console.log(menuLinks);
		/* Result
			HTMLCollection(3) [a.menuLink, a.menuLink, a.menuLink]
		*/
	</script>
</body>
</html>
```

##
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

##
## changeClass()

### Description

Is a shortcut to [classList.replace()](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList#Methods).

### Syntax

```javascript
element.changeClass(from, to);
```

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
		firstMenuLink.changeClass('menuLink', 'newLink');
		console.log(firstMenuLink);
		/* Result
			<a class='newLink'>Menu 1</a>
		*/
	</script>
</body>
</html>
```

##
## css()

### Description

Sets a single or multiple styles to an element

### Syntax

```javascript
// set a single style to an element
element.css(styleName, styleValue);

// set multiple styles to an element
element.css({
   styleName1: styleValue1,
   styleName2: styleValue2,
   styleName3: styleValue3
});
```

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
		// set a single style to an element
		app.css('color','lime');
		console.log(app);
		/* Result
			<div id="app" style='color: lime'>
		*/

		// set multiple styles to an element
		app.css({
			backgroundColor: 'pink',
			fontSize: '21px',
			fontWeight: 'bold',
			width: '100px',
			height: '150px'
		});
		console.log(app);
		/* Result
			<div id="app" style='color: lime; background-color: pink, font-size: 21px, font-weight: bold, width: 100px, height: 150px'>
		*/
	</script>
</body>
</html>
```

##
## hide()

### Description

Changes the element's display to none

### Syntax

```javascript
element.hide();
```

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
		app.hide();
		console.log(app);
		/* Result
			<div id="app" style='display: none'>
		*/
	</script>
</body>
</html>
```

##
## html()

### Description

Sets or gets the innerHTML of an element

### Syntax

```javascript
// sets the innerHTML of an element
element.html(text);

// gets the innerHTML of an element
element.html();
```

### Return Value

If you're getting the element's innerHTML then it will return the value of it's innerHTML.

If you're setting the element's innerHTML then it will return the element you just manipulated so you can chain these methods.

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
		// setting an element's innerHTML
		app.html('Hello World!');
		console.log(app);
		/* Result
			<div id="app">
				Hello World!
			</div>
		*/

		// getting an element's innerHTML
		let innerHTML = app.html();
		console.log(innerHTML);
		/* Result
			Hello World!
		*/		
	</script>
</body>
</html>
```

##
## on()

### Description

Adds an Event Listener to an element and calls the callbackFunction whenever the specified event is delivered to the element.

### Syntax

```javascript
element.on(eventName, callbackFunction, [options, propagate]);
```

### Parameters

eventName - A case-sensitive string representing the [event type](https://developer.mozilla.org/en-US/docs/Web/Events) to listen for.
callbackFunction - this function will be called whenever the specified event is delivered to the element.
options **_(Optional)_** - An options object that specifies characteristics about the event listener. The available options are:
- capture - A `Boolean` indicating that events of this type will be dispatched to the registered listener before being dispatched to any EventTarget beneath it in the DOM tree. [Event Capturing and Bubbling Explained](https://www.sitepoint.com/event-bubbling-javascript/)
- once - A `Boolean` indicating that the listener should be invoked at most once after being added. If true, the listener would be automatically removed when invoked.
- passive - A `Boolean` which, if true, indicates that the function specified by listener will never call preventDefault(). If a passive listener does call preventDefault(), the user agent will do nothing other than generate a console warning

Options can also be a `Boolean` indicating whether the event will use a capture method for dispatching events. The options default value is `false`

- propagate **_(Optional)_** - A `Boolean` which indicates whether the event will dispatch/trigger any other events from other elements during it's event propagation. It's default value is `true`.

### Return Value

The element you just manipulated so you can chain these methods.

### Example

```html

```



## qsa()

### Description

Is a shortcut to [querySelectorAll()](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelectorAll).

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

## qs(selector)

### Description

Is a shortcut to [querySelector()](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelector).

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
		let firstMenuLink = app.qs('.menuLink');
		console.log(firstMenuLink);
		/* Result
			<a class='menuLink'>Menu 1</a>
		*/
	</script>
</body>
</html>
```