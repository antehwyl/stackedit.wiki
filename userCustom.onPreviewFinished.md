#[`onPreviewFinished`](https://github.com/benweet/stackedit/blob/master/doc/developer-guide.md#pagedown-events "see documentation")

#Internal linking between StackEdit documents

Using an escaped URL format `[Link](Title%20of%20the%20Document)`.

See [open another document by clicking on link rather than "select document" · Issue #195 · benweet/stackedit](https://github.com/benweet/stackedit/issues/195)

```javascript
userCustom.onPreviewFinished = function() {
	doRender();
    $('#preview-contents a').click(function(e) {
	    /* not an internal link, open in _blank */
        var href = $(this).attr('href');
        if( $(this)[0].hostname !== 'stackedit.io' ) {
	        $(this).attr('target', '_blank');
	        return true;
        }
        var anchor;
        var anchorIndex = href.indexOf('#');
        if(anchorIndex !== -1) {
            anchor = href.substring(anchorIndex);
            href = href.substring(0, anchorIndex);
        }
        var fileDesc = _.find(fileSystem, function(fileDesc) {
	        var uriDecode = decodeURI(href);
	        if(uriDecode == fileDesc.title)
		        return fileDesc.fileIndex;
            return;
        });
        if(!fileDesc) {
            return true;
        }
        e.preventDefault();
        fileMgr.selectFile(fileDesc);
        if(anchor) {
            // Use setTimeout to wait for preview to perform
            setTimeout(function() {
                document.location.href = anchor;
                // Trigger a scroll event on the preview in order Scroll Link to scroll the editor
                $(".preview-container").scroll();
            }, 100);
        }
        return false;
    });
};

/**
 * Checklist rendering
 * https://github.com/benweet/stackedit/issues/324
 * was: userCustom.onPreviewFinished = function
 */
function doRender() {
    $('#preview-contents dd').each(function() {
        $(this).html(function(index,html){
            return html.replace(/\[\]/g,'<i class="icon-check-empty"></i>');
        });
        $(this).html(function(index,html){
            return html.replace(/\[\*\]/g,'<i class="icon-check"></i>');
        });
    });
    $('#preview-contents li').each(function() {
        $(this).html(function(index,html){
            return html.replace(/\[\]/g,'<i class="icon-check-empty"></i>');
        });
        $(this).html(function(index,html){
            return html.replace(/\[\*\]/g,'<i class="icon-check"></i>');
        });
    }); 
}
```