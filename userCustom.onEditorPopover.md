#`onEditorPopover`

##Add a comment number side by side with the author name.

<kbd>  
![](https://cloud.githubusercontent.com/assets/1542052/4517836/d0b47d56-4c5b-11e4-8393-77dba0a14176.png)</kbd>

Related: [Issue #559](../issues/559)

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