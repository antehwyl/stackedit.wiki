#`onEditorPopover`

```javascript
userCustom.onEditorPopover = function() {
    setTimeout( function(){
        if( $('.comments-popover .popover').length === 1 ) {
            var count = 1;
            $('.comments-popover .popover .discussion-comment-list .comment-block').each(function(){
                var text = $(this).find('.comment-author');
                text.html( '<i class="icon-comment"></i>' + text.text() + '<span style="color: #DEDEDE;font-weight:normal">:' + count + '</span>' );
                console.log(count,text)
                count++;
            });
        }
    }, 500 );
};
```