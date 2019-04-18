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

Is a shortcut to `[createElement()](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement)`

## cdf()

'cdf()` 
