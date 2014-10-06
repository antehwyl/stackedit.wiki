#[`onFileOpen`](https://github.com/benweet/stackedit/blob/master/doc/developer-guide.md#file-operation-events "see documentation")

##Add CSS depending on the file name

```javascript
userCustom.onFileOpen = function(){
    
	var titles = ['{oficial}', '{dummy}'];
	if( ~$.inArray( fileMgr.currentFile.title, titles ) ) {
		$('head').append('<style id="title-css">#preview-contents {color: green} .thm {border:solid 1px #ccc;}</style>');
	} else {
		$('#title-css').remove();
	}
};
```

##Inspect each file publisher and sync information. 

Full code at [issue #539](../issues/539).

```javascript
userCustom.onFileOpen = function ( fileDesc, textContent ) {
    var gdriveId = findSync( fileDesc.syncLocations, 'gdrive' );
    var gistId   = findPublisher( fileDesc.publishLocations, 'gistId' );
    var wpUrl    = findPublisher( fileDesc.publishLocations, 'wordpress' );
};

/**
 * Inspect fileDesc.publishLocations
 */
function findPublisher( locations, providerId ) {
    var response = false;
    for ( var key in locations ) {
        var obj = locations[key];
        if( obj[providerId] ) {                               // Gist
            response = new Object();
            response.fileid = obj[providerId];
            response.filename = obj.filename;
        }
        else if( obj['site'].indexOf(providerId) > -1 )       // WordPress
            response = obj['site'] + '/?p=' + obj['postId'];
    }
    return response;
}

/**
 * Inspect fileDesc.syncLocations
 */
function findSync( locations, providerName ) {
	var return_value = false;
    for (var key in locations ) {
        var obj = locations[key];
        if( obj['syncIndex'].indexOf(providerName) > -1 && 'gdrive' === providerName ) {
            return_value = obj['id'];
        }
        if( obj['syncIndex'].indexOf(providerName) > -1 && 'dropbox' === providerName ) {
            return_value = obj['path'];
	    }
    }
    return return_value;
}
```