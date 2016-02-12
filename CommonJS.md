**These instructions apply to v4 and up. If you are looking for instructions for older version, please see the [original manual](http://alexgorbatchev.com/SyntaxHighlighter).**

SyntaxHighlighter exposes CommonJS API.

# Using a Brush

This works in the browser and in Node.js. See the [[API]] for more details.

```js
import PhpBrush from 'brush-php';

const brush = new PhpBrush();
const html = brush.getHtml('/* hello foo bar world! /*', {gutter: false});
```

# Using SyntaxHighlighter

This only works in the browser. See the [[API]] for more details.

```js
import SyntaxHighlighter, {registerBrush} from 'syntaxhighlighter';
import PhpBrush from 'brush-php';

registerBrush(PhpBrush);
SyntaxHighlighter.highlight({gutter: false});
```
