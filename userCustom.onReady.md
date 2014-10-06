#[`onReady`](https://github.com/benweet/stackedit/blob/master/doc/developer-guide.md#core-events "see documentation")

##Custom keyboard shortcuts

The following is just one of the first versions of the code, things got more complex at [Custom keyboard shortcuts · Issue #92](https://github.com/benweet/stackedit/issues/92).

> Type `eq + tab` to get an equation `($$ $$)`, `fr + tab` to get a `fraction (\frac{}{})`, `ma + tab` for a matrix.

```javascript
userCustom.onReady = function() {
    var $textarea = $('#wmd-input');

    function insertSnippet(prefix, selection, suffix, combo) {
        var value = $textarea.val();
        var caretPos = $textarea[0].selectionStart - (combo.length-3)/2 - 1;
        $textarea.val(value.substring(0, caretPos) + prefix + selection + suffix + value.substring($textarea[0].selectionEnd));
        $textarea[0].selectionStart = caretPos+prefix.length;
        $textarea[0].selectionEnd = $textarea[0].selectionStart+selection.length;
    }

    var binders = [{
        'keys': 'e q tab',
        'prefix': '$$',
        'select': ' ',
        'suffix': '$$'
    }, {
        'keys': 'm a tab',
        'prefix': '\\begin{pmatrix}\n',
        'select': ' 1 & 2 \\\\\n 3 & 4',
        'suffix': '\n\\end{pmatrix}'
    }, {
        'keys': 'f r tab',
        'prefix': '\\frac{',
        'select': ' ',
        'suffix': '}{}'
    }, {
        'keys': 'i n f tab',
        'prefix': '\\infty',
        'select': '',
        'suffix': ''
    }
    ];

    binders.forEach(function (ev, id, array) {
         Mousetrap.bind(ev.keys, function(e,combo) {
            var prefix = ev.prefix;
            var selection = ev.select;
            var suffix = ev.suffix;
            insertSnippet(prefix, selection, suffix, combo);    
        });
    });
};
```