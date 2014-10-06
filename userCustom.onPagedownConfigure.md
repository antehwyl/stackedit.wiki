#[`onPagedownConfigure`](https://github.com/benweet/stackedit/blob/master/doc/developer-guide.md#pagedown-events "see documentation")

##Shortcodes
See [How to create 'simplelinks' in stackedit? · Issue #401](https://github.com/benweet/stackedit/issues/401)

>when you write [google:stackedit] it will generate a link to Google search with the proper query parameter.

```javascript
userCustom.onPagedownConfigure = function(editor) {
    var converter = editor.getConverter();
    converter.hooks.chain("preConversion", function(text) {
        return text.replace(/\[google:(.*?)\]/g, function(wholeMatch, m1) {
            return '<a target="blank" href="https://www.google.com/search?q=' + encodeURIComponent(m1) + '">Search google: ' + m1 + '</a>';
        });
    });
};
```

##Custom markdown/html

See [Can we define some new rules for markdown engine? · Issue #34](https://github.com/benweet/stackedit/issues/34)

```javascript
/**
 * 
 * https://github.com/benweet/stackedit/issues/34
 */
userCustom.onPagedownConfigure = function(editor) {
    var converter = editor.getConverter();
    converter.hooks.chain("preBlockGamut", function(text, blockGamutHookCallback) {
        return text.replace(/<thm>([\s\S]*?)<\/thm>/g, function(wholeMatch, m1) {
            return '<div class="thm">' + blockGamutHookCallback(m1) + '</div>';
        });
    });
};
```

##Recognize Stack Exchange language hints

Unfortunately, the workaround needs that we close the block with `<!-- end -->`.

See [Add Stack Exchange flavored syntax · Issue #361](https://github.com/benweet/stackedit/issues/361)

```javascript
/**
 * Fake Stack Exchange syntax highlight, needs closing <!--end-->
 * https://github.com/benweet/stackedit/issues/361
 */
userCustom.onPagedownConfigure = function(editor) {
    var converter = editor.getConverter();
    converter.hooks.chain("preConversion", function(text) {
        text = text.replace(/(\r\n|\r|\n)<!-- language: lang-javascript -->/g, '\r```javascript' );
        text = text.replace(/(\r\n|\r|\n)<!-- language: lang-php -->/g, '\r```php' );
        text = text.replace(/(\r\n|\r|\n)<!-- end -->/g, '\r```' );
        return text;
    });
};
```