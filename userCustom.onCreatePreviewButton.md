#[`onCreatePreviewButton`](https://github.com/benweet/stackedit/blob/master/doc/developer-guide.md#ui-layout-events "see documentation")

##Preview button with theme switcher

<kbd>  
![](https://cloud.githubusercontent.com/assets/1542052/4517576/f54789ae-4c44-11e4-89a2-967cf7379bb5.png)</kbd>

<sup>Developer note: I just copied the HTML from the settings page and the dropdown worked with live preview. Only later I noticed that this breaks the original dropdown on the Settings section. The CSS rule will hide that.</sup>

```javascript
(function(userCustom, document, localStorage) {
 
    userCustom.onReady = function() {
        var styles = [];
        styles.push('#tabpane-settings-basic .form-group:nth-of-type(2) {display:none}');
        $('<style/>').html(styles.join('')).appendTo('head');       
    }
 
    userCustom.onCreatePreviewButton = function() {
        var previewContents = $('#preview-contents');
        
        var button = $('<select id="input-settings-theme" class="form-control"><option value="blue" selected>Blue</option><option value="default">Default</option><option value="gray">Gray</option><option value="night">Night</option><option value="school">School</option></select>');
        
        setTimeout( function(){ // only works with this
            var saved = localStorage.getItem('themeV4');
            $('#input-settings-theme').val(saved); 
        }, 500);
        
        button.on('change', function() {
            localStorage.setItem('themeV4', $(this).val() );
        });
        
        return button[0];
    };
 
})(userCustom, document, window.localStorage);
```

##Add two buttons
[Icons](https://stackedit.io/res/libs/fontello/demo.html)
```javascript
userCustom.onCreatePreviewButton = function() {
    var elements = '<div>'
        + '<button class="btn btn-success" id="bt-rocket"><i class="icon-rocket"></i></button>'
        + '<button class="btn btn-success" id="bt-menu"><i class="icon-menu"></i></button>'
        + '</div>';
    return $(elements)[0];
};
```
![](https://cloud.githubusercontent.com/assets/1542052/4521071/6907c5fe-4d06-11e4-86da-89403f5fbe3f.png)