**This applies to all versions of SyntaxHighlighter**

:moneybag: :moneybag: :moneybag: **Please [click here to donate via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=2930402) and just like they say on TV – give generously! It motivates me to keep working on this (12 years now and counting).**

# Strange tags in the output?

Are you expecting

```java
Map<String, String> v = new HashMap<String, String>();
```

but getting?

```java
Map<string, string=""> v = new HashMap<string, string="">();
</string,></string,>
```

If the answer is yes, please don't file another [html escape](https://github.com/syntaxhighlighter/syntaxhighlighter/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22brush+request%22+) bug, read on.

If you are using `<pre />` tags, unfortunately you have to replace all `<` characters with `&lt;`, otherwise browsers think you have unclosed HTML tags.

Your actual HTML code should be:

```html
<pre class="brush: java">
Map&lt;String, String> v = new HashMap&lt;String, String>();
</pre>
```

or use the `<script />` tag instead:

```html
<script type="text/syntaxhighlighter" class="brush: java"><![CDATA[
Map<String, String> v = new HashMap<String, String>();
]]></script>
```

Please see [[Usage]] for more details on the subject.