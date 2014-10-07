#[[UserCustom extensions|UserCustom extensions]]
###Create a fixed TOC navigator
Clone the TOC box and fix it on the top right of the window. The clone is hidden by default, just mouseover that it appears. 

<sup>Inspired by [Feature Request: Option to show the TOC in it's own fixed pane to allow for fast document navigation... · Issue #566](https://github.com/benweet/stackedit/issues/566).</sup>

![cloned toc box](https://cloud.githubusercontent.com/assets/1542052/4549015/e6895534-4e59-11e4-931d-89733b95d55c.png)


```javascript
/**
* StackEdit extension
* Creates a copy of the TOC and fixes it to the top left
*/
userCustom.onReady = function() {
    setTimeout( doCloneToc,500 );
}

function doCloneToc() {
    $('.extension-preview-buttons.animate').find('.table-of-contents').parent()
        .clone().prependTo('.layout-wrapper-l2').attr('id','my-toc');
    $('<i class="icon-list"></i>').prependTo('#my-toc');
    $('#my-toc h3,#my-toc hr').remove();
    $('#my-toc')
        .mouseover(function() {
            if ( $('#my-toc ul li').length > 0 ) {
            	$(this).css({'opacity':1,'right':'-2px'});
        	}
        })
        .mouseout(function() {
            if ( $('#my-toc ul li').length > 0 ) {
        	    $(this).css({'opacity':.15,'right':'-190px'});
    	    }
        });
    appendCSS();
}

function appendCSS() {
    $('head').append('\
<style id="title-css">\
        #my-toc {position:fixed; top:96px;  right:-190px; display:block; width:210px; overflow:scroll; max-height: 200px; opacity:.15}\
        #my-toc .toc { margin-left: -30px !important; }\
        #my-toc .toc ul li { margin-left:-20px }\
        #my-toc i.icon-list { position: absolute; right: 0; color: #BC2222; }\
</style>'
    );
}
```