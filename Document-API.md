# Document API

### Description

These API's is basically just a shortcut or sugarcoat to shorten the time you need to type long function names. Although this is not recommended but it's better to shorten the `document` object and store it in a variable globally. What I use is the `$` sign for easy typing.

Example:
```javascript

   window.$ = document;
   let app = $.getElementById('app');
   let menus = $.getElementsByClassName('menu');
   let contentParagraphs = $.querySelectorAll('.content p');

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

