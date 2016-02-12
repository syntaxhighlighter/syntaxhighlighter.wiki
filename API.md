**These instructions apply to v4 and up. If you are looking for instructions for older version, please see the [original manual](http://alexgorbatchev.com/SyntaxHighlighter).**

# Brush API

Every SyntaxHighlighter brush extends `BaseBrush` class defined in [brush-base](https://github.com/syntaxhighlighter/brush-base). See [[Making a Brush]] if you want to create a custom brush.

* `getKeywords(str)`

* `forHtmlScript(regexGroup)`

* `getHtml(code, params = {})`

# SyntaxHighlighter API

`syntaxhighlighter` module exposes these methods:

* `default` (aka `SyntaxHighlighter`)
  * `highlight(params = {}, element = null)`

* `registerBrush(BrushClass)`

* `clearRegisteredBrushes()`