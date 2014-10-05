#HTML export template with highlighting
From the blog post [Pacini's Space: Markdown - StackEdit's HTML export template with highlighting by using Prettify or Highlight.js and personalized markDown.css](http://pacinispace.blogspot.com.es/2013/07/write-in-markdown-stackedit-with-custom.html)

> The wonder comes when you can set a custom template:
> 
> - `>Settings >Publish >Template` 
>  This makes possible to export a valid HTML which has included the script to load MathJax, Prettify and a custom CSS by going to:  
> 
> - `>Save as... >Save using template` 
>  My custom CSS is an extension of the beautiful Markdown.css.

####View files: [[Template files|Template.Pacini]]

#Export to PDF with page breaks
Add the following to the PDF Template under <kbd>Settings</kbd> &raquo; <kbd>Advanced</kbd> and use `<div class="pagebreak"></div>` in StackEdit where the page break should be.
```HTML
<style>
.pagebreak
{
    page-break-after: always;
}
</style>
```

<sup>Source: [Include PDF pagebreak instructions in markdown - MarkdownPad Forums](http://forums.markdownpad.com/discussion/143/include-pdf-pagebreak-instructions-in-markdown/p1)</sup>