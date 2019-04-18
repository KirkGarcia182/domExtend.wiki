# Main API Reference

## Description

This is API reference for manipulating the DOM
##
## addClass()

### Description

adds a new class or classes to the element.

### Syntax

```javascript

   let myDiv = $.ce('div').addClass('class1 class2 class3 class4 class5');

```

### Parameters

A `String` containing the class or classes you want to add to the element, classes should be separated by a white space

### Return Value

The element you just manipulated so you can chain these methods.
##
## appendTo()

### Description

Inserts the element after the last childNode of the parentElement

### Syntax

```javascript

   let list = $.ce('ul');
   let listItem = $.ce('li').appendTo(list);

```

### Parameters

A `HTMLElement` where the current element will be added to

### Return Value

The element you just manipulated so you can chain these methods.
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

## qsa(selector)

### Description

Is a shortcut to [querySelectorAll()](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll). But instead of returning a `NodeList` it will return an array, the reason for this is because this project also extends the Array Prototype to manipulate multiple DOM Elements.

## qs(selector)

### Description

Is a shortcut to [querySelector()](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector).