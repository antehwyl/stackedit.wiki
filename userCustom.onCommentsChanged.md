#[`onCommentsChanged`](https://github.com/benweet/stackedit/blob/f43e33a961a2a3ca9b5bc5f88a110aadbacde07a/public/res/eventMgr.js#L213 "see code")

Currently on discussion on [Manipulating comments with onCommentsChanged · Issue #559](https://github.com/benweet/stackedit/issues/559)

```javascript
userCustom.onCommentsChanged = function( fileDesc ){
    if( !$.isEmptyObject(fileDesc._discussionList) ) {
        var list = fileDesc._discussionList[first].commentList,
            total = ( list.length - 1 );
        for ( first in fileDesc._discussionList ) break; // grab first key and exit

        if( list[total].content.indexOf('del:') === 0 ) {
            var to_del = parseInt( list[total].content.split(':')[1] , 10 ) - 1;
            console.log('issued a command to del #'+to_del + ' = '+list[to_del].content);
            fileDesc._discussionList[first].commentList.splice( total, 1 );
            fileDesc._discussionList[first].commentList.splice( to_del, 1 );
            //fileMgr.currentFile = fileDesc;
        }
    }
}
```