Welcome to the stackedit wiki!

###Bookmarklet to open current page (`.md`) in Stackedit:
<a href="javascript:(function(){ window.location.href = 'http://benweet.github.io/stackedit/viewer.html?url=' + window.location.href; })()" title="StackEdit This">StackEdit This</a>

    javascript:(function(){ window.location.href = 'http://benweet.github.io/stackedit/viewer.html?url=' + window.location.href; })()


###How to export to PDF with page breaks:
add: 
```HTML
<style>
.pagebreak
{
    page-break-after: always;
}
</style>
```
to the PDF Template under Settings>Advanced  
use `<div class="pagebreak"></div>` in StackEdit where the pagebreak should be

[found here](http://forums.markdownpad.com/discussion/143/include-pdf-pagebreak-instructions-in-markdown/p1)