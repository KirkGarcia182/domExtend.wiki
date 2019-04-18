# Main API Reference

## Description

This is API reference for manipulating the DOM
##
## addClass(classes)

### Description

adds a new class or classes to the element.

### Syntax

```javascript
   let app = $.byId('app').addClass('class1 class2 class3 class4 class5');
```

### Parameters

A `String` containing the class or classes you want to add to the element, classes should be separated by a white space

### Return Value

The element you just manipulated so you can chain these methods.
##
## appendTo(parentElement)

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
## attr(attributeName, value)

### Description

This method can set a single attribute by passing a `String` on all parameters.

This method can also set multiple attributes by passing an [Object Literal](https://www.dyn-web.com/tutorials/object-literal/) in the first parameter. The key should represent the attributeName you want to add and the value will hold the value you want the attribute to have

This method can get a single attribute by passing a `String` containing the attributeName you want to get in the first parameter.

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

Second parameter is a `String` containing the attribute value you want to set if you have passed a `String` on the first parameter. It is **Optional** if you just want to get the attribute value, or you passed an `Object Literal` in the first parameter.

### Return Value

The element you just manipulated so you can chain these methods.
##
## appendTo(parentElement)