#[`onCreateButton`](https://github.com/benweet/stackedit/blob/master/doc/developer-guide.md#ui-layout-events "see documentation")

Create a button to jump *easily* to the UserCustom Extension text box inside <kbd>Settings</kbd> &raquo; <kbd>Extensions</kbd> &raquo; <kbd>UserCustom extension</kbd>. With one click, it will execute 4 clicks, scroll the window down and select all the text in the textarea. It's just a matter of pasting our custom code.

<kbd>  
![](https://cloud.githubusercontent.com/assets/1542052/4517692/f362f8f4-4c4d-11e4-9d22-d8e8e38b3b9d.png)</kbd>

```javascript
userCustom.onCreateButton = function() {
    var button = $('<button class="btn btn-success" title="Open UserCustom extension box"><i class="icon-cog-alt"></i></button>');
    button.click(function() {
        $('button.toggle-button').click()
        $('a.action-load-settings').click();
        $('a.action-load-settings[href^="#tabpane-settings-extensions"]').click();
        $('a.accordion-toggle.collapsed[href^="#accordion-extensions-collapse-userCustom"]').click();
        setTimeout(function(){
            $('.modal.fade.modal-settings.in').animate({ scrollTop: 2000 }, 'fast');
            $('#textarea-usercustom-code').focus();
            $('#textarea-usercustom-code').select();
        }, 500);
    });
    return button[0];
};
```

See 

 - [Feature request: Support for user-defined code snippets · Issue #163](https://github.com/benweet/stackedit/issues/163) 
 - [Direct links to published documents · Issue #539](https://github.com/benweet/stackedit/issues/539)
 - [Add CSS only to some documents · Issue #546](https://github.com/benweet/stackedit/issues/546)
 - [How to create two buttons with onCreateButton? · Issue #547](https://github.com/benweet/stackedit/issues/547)