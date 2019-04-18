# Document API

### Description

These API's is basically just a shortcut or sugarcoat to shorten the time you need to type long function names. Although this is not recommended but it's better to shorten the `document` object and store it in a variable globally. What I use is the `$` sign for easy typing.

Example:
```javascript

   // let '$' sign hold the document object globally
   window.$ = document;

   // normal way to get an element with a specific id
   let app1 = $.getElementById('app');
   // domExt way to get an element with a specific id
   let app2 = $.byId('app');

   // normal way to get an element or elements with a specific class
   let menus1 = $.getElementsByClassName('menu');
   // domExt way to get an element or elements with a specific id
   let menus2 = $.byClass('menu');

   // normal way to get an element or elements using querySelectorAll
   let contentParagraphs1 = $.querySelectorAll('.content p');
   // domExt way to get an element or elements using querySelectorAll
   let contentParagraphs2 = $.qsa('.content p');

   // normal way to create an element
   let myDiv1 = $.createElement('div');
   // domExt way to create an element
   let myDiv2 = $.ce('div');

   // normal way to create a documentFragment
   let myFragment1 = $.createDocumentFragment();
   // domExt way to create a documentFragment
   let myFragment2= $.cdf();

```

## ce(elementName)

### Description

Is a shortcut to [createElement()](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement)

## cdf()

### Description

Is a shortcut to [createDocumentFragment()](https://developer.mozilla.org/en-US/docs/Web/API/Document/createDocumentFragment)

## byId(id)

### Description

Is a shortcut to [getElementById()](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById)

## byClass(class)

### Description

Is a shortcut to [getElementsByClassName()](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByClassName). But instead of returning a `HTMLCollection` it will return an array, the reason for this is because this project also extends the Array Prototype to manipulate multiple DOM Elements.

## qsa(selector)

### Description

Is a shortcut to [querySelectorAll()](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll). But instead of returning a `NodeList` it will return an array, the reason for this is because this project also extends the Array Prototype to manipulate multiple DOM Elements.

## qs(selector)

### Description

Is a shortcut to [querySelector()](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector).

