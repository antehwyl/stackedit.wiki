#[`onEditorPopover`](https://github.com/benweet/stackedit/blob/f43e33a961a2a3ca9b5bc5f88a110aadbacde07a/public/res/eventMgr.js#L207 "see code")

##Add a comment number side by side with the author name.

<kbd>  
![](https://cloud.githubusercontent.com/assets/1542052/4517841/53ba9b4a-4c5c-11e4-9698-20fe0b08285e.png)</kbd>

Related: [Issue #559](../issues/559)

```javascript
userCustom.onEditorPopover = function() {
    setTimeout( function(){
        if( $('.comments-popover .popover').length === 1 ) {
            var count = 1;
            $('.comments-popover .popover .discussion-comment-list .comment-block').each(function(){
                var text = $(this).find('.comment-author');
                text.html( '<i class="icon-comment"></i>' + text.text() + '<span style="color: #DEDEDE;font-weight:normal">:' + count + '</span>' );
                count++;
            });
        }
    }, 1000 );
};
```

And the CSS to expand the comments box:

```javascript
userCustom.onReady = function() {
    $('head').append('<style id="title-css">\
        #preview-contents {color: green} .thm {border:solid 1px #ccc;}\
        .comments-popover .popover { max-width: 400px !important; width: 400px; }\
        .comments-popover .popover .popover-content .scrollport { max-height: 360px !important; }\
        .comments-popover .popover .popover-content { height: 360px; max-height: 360px; }</style>');   
}
```