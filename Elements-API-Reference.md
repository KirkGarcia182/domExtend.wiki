# Elements API Reference

## Description

These set of API's will help you manipulate HTML Elements

##
## addClass()

### Description

adds a new class or classes to the element.

### Syntax

```javascript
element.addClass(classNames);
```

### Parameters

classNames- A `String` containing the class or classes you want to add to the element, classes should be separated by a white space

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

Is a shortcut to [addEventListener()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener).

### Syntax

```javascript
element.on(type, listener[, options]);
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

		let link = $.qs('.menuLink');
		link.on('click', e => console.log('Menu 1 clicked!'));
		/* Result
			Menu 1 clicked!
		*/		
	</script>
</body>
</html>
```

##
## parent()

### Description

Gets the parent element of the element, you can specify the depth on which how many generations of parent element you want to get from the current element. The highest parent you can get is [document](https://developer.mozilla.org/en-US/docs/Web/API/Document_object_model/Using_the_W3C_DOM_Level_1_Core) because document doesn't have any parent.

### Syntax

```javascript
element.parent([depth]);
```

### Parameters

depth **_(Optional)_** - is an `Integer` denoting how many generations of parent element you want to get from the current element. Default value is 1, which means the first generation parent of the current element.

### Return Value

The parent element denoted by the depth or the document, the highest parent in the DOM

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

		let link = $.byId('app');
		console.log(app.parent());
		/* Result
			<body>...<body>
		*/

		console.log(app.parent(1));
		/* Result
			<body>...<body>
		*/

		console.log(app.parent(2));
		/* Result
			<html>...<html>
		*/

		console.log(app.parent(9999999999));
		/* Result
			#document
		*/
	</script>
</body>
</html>
```

##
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

##
## removeAttr()

### Description

Removes an attribute from an element or multiple attributes from an element which is separated by a white-space

### Syntax

```javascript
element.removeAttr(attributeNames);
```

### Parameters

attributeNames - A `String` containing the name or names of the attributes you want to remove, separated by a white-space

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
		app.attr({
			title: 'domExt is the best!',
			style: 'color: lime',
			class: 'class1'
		});

		app.removeAttr('title style class');
		console.log(app);
		/* Result 
			<div id='app'>...</div>
		*/
	</script>
</body>
</html>
```

##
## removeClass()

### Description

Removes single or multiple classes from an element, when denoting multiple classes to be removed, just separate each classNames with a white-space.

### Syntax

```javascript
element.removeClass(classNames);
```

### Parameters

classNames - A `String` containing the class name or class names which will be removed, separated by a white-space.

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
		app.addClass('class1 class2 class2 class4 class5');

		app.removeClass('class1 class3 class5');
		console.log(app);
		/* Result 
			<div id='app' class='class2 class4'>...</div>
		*/
	</script>
</body>
</html>
```

##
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

##
## show()

### Description

Changes the elements display depending on the passed parameter. If no parameter was passed then it will change the element's display to `inherit`

### Syntax

```javascript
element.show([display])
```

### Parameters

display **_(Optional)_** - A `String` that represents what the display value of the element is.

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

		app.show();
		console.log(app);
		/* Result
			<div id='app' style='display: inherit'>
		*/

		app.hide();
		app.show('inline-block');
		console.log(app);
		/* Result
			<div id='app' style='display: inline-block'>
		*/
	</script>
</body>
</html>
```

##
## text()

### Description

Sets or gets the textContent of the element

### Syntax

```javascript
// sets the textContent of the element
element.text(text);

// gets the textContent of the element
element.text();
```

### Parameters

text - A `String` that will represent the elements text content

### Return Value

The element you just manipulated or the text content of the element.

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
		app.text('Hello World!');
		console.log(app);
		/* Result
			<div id='app'>
				Hello World!
			</div>
		*/

		let content = app.text();
		console.log(content);
		/* Result
			Hello World!
		*/
	</script>
</body>
</html>
```

##
## toggleClass()

### Description

The element's class is switched between the two passed parameter classnames.

### Syntax

```javascript
element.toggleClass(class1, class2);
```

### Parameters

class1 - A `String` representing the classname of the element that will be switch between class2.
class2 - A `String` representing the classname of the element that will be switch between class1.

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
		app.addClass('theme1');

		app.toggleClass('theme1', 'theme2');
		console.log(app);
		/* Result
			<div id="app" class='theme2'>
		*/

		app.toggleClass('theme1', 'theme2');
		console.log(app);
		/* Result
			<div id="app" class='theme1'>
		*/
	</script>
</body>
</html>
```

##
## toggleText()

### Description

The element's innerHTML is switched between the two passed parameter texts.

### Syntax

```javascript
element.toggleText(text1 ,text2);
```

### Parameters

text1 - A `String` representing the text that will be switched between text2.
text2 - A `String` representing the text that will be switched between text1.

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
		app.html('Hello World');

		app.toggleText('Hello World', 'Good Day');
		console.log(app);
		/* Result
			<div id="app">
				Good Day
			</div>
		*/

		app.toggleText('Hello World', 'Good Day');
		console.log(app);
		/* Result
			<div id="app">
				Hello World
			</div>
		*/
	</script>
</body>
</html>
```

##
## trigger()

### Description

Will trigger the elements event based on the passed parameters. It can trigger both [Normal Events](https://developer.mozilla.org/en-US/docs/Web/API/Event/Event) and [Custom Events](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent/CustomEvent).

### Syntax

```javascript
element.trigger(eventName [, isCustomEvent, customEventInit]);
```

### Parameters

eventName - A `String` representing the name of the event you want to trigger
isCustomEvent **_(Optional)_** - A `Boolean` that states whether the event being triggered is a `Custom Event`.
customEventInit **_(Optional)_** - [customEventInit explained](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent/CustomEvent#Parameters)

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
		// register a normal event listener
		app.on('click', e => console.log('Normal Event Triggered!'));
		// register a custom event listener
		app.on('myCustomEvent', e => console.log(e.detail));

		app.trigger('click');
		/* Result
			Normal Event Triggered!
		*/

		app.trigger('myCustomEvent', true, {detail: 'Custom Event Triggered'});
		/* Result
			Custom Event Triggered
		*/
	</script>
</body>
</html>
```

##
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

##
## qs()

### Description

Is a shortcut to [querySelector()](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelector).

### Syntax
```javascript
element.qs(selector);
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
		let firstMenuLink = app.qs('.menuLink');
		console.log(firstMenuLink);
		/* Result
			<a class='menuLink'>Menu 1</a>
		*/
	</script>
</body>
</html>
```