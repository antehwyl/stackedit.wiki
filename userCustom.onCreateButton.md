#`onCreateButton`

Create a button to jump *easily* to the UserCustom Extension text box inside <kbd>Settings</kbd> &raquo; <kbd>Extensions</kbd> &raquo; <kbd>UserCustom extension</kbd>. With one click, it will execute 4 clicks, scroll the window down and select all the text in the textarea. It's just a matter of pasting our custom code.

<kbd>  
![](https://cloud.githubusercontent.com/assets/1542052/4517692/f362f8f4-4c4d-11e4-9d22-d8e8e38b3b9d.png)</kbd>

See [Feature request: Support for user-defined code snippets · Issue #163](https://github.com/benweet/stackedit/issues/163) and [How to create two buttons with onCreateButton? · Issue #547](https://github.com/benweet/stackedit/issues/547)

```javascript
/**
 * Custom button on top menu
 * https://github.com/benweet/stackedit/issues/163
 * 
 * Easy access to the User Custom code.
 */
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