Welcome to the StackEdit wiki!

###Bookmarklet to open current page (`.md`) in StackEdit Viewer:

```javascript
javascript:(function(){ window.location.href = 'https://stackedit.io/viewer#!url=' + window.location.href; })()
```

###How to export to PDF with page breaks:
Add the following to the PDF Template under <kbd>Settings</kbd> &raquo; <kbd>Advanced</kbd> and use `<div class="pagebreak"></div>` in StackEdit where the page break should be.
```HTML
<style>
.pagebreak
{
    page-break-after: always;
}
</style>
```

<sup>[Source](http://forums.markdownpad.com/discussion/143/include-pdf-pagebreak-instructions-in-markdown/p1 "Include PDF pagebreak instructions in markdown - MarkdownPad Forums")</sup>