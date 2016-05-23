# Make image size adjustable

The normal markdown spec doesn't support image resizing. However, when using images in the markdown document it can be of tremendous help, instead of writing the full HTML code, to use the usual markdown syntax with a little extra flavor if you only want to resize your image.

To make the image size adjustable, simply include the following snippet as your user custom extension.
It uses a simple syntax of `![Alternative text](URL "Optional title" =widthxHeight)` where the alternative text and image URL must not be ommitted, the title is optional (simply skip the quotes) and either width or height must be entered. (You can specify the height only by using `=xHeight`. Width and height must be specified as integers or as a percentile with a trailing '%' and are directly used in the proper HTML attributes. (*Note though that in HTML5 percentiles have been dropped, so browser display for these might vary*)

*Notes*: This snippet does not touch any image syntax that does not include the width or height specification. Also, it is run `preConversion` to prevent the automatic link conversion for the image URL.

### Examples:

```
![Funky octocat](https://octodex.github.com/images/daftpunktocat-thomas.gif)
  =>  <img src="https://octodex.github.com/images/daftpunktocat-thomas.gif" alt="Funky octocat" title="" />

![Funky octocat](https://octodex.github.com/images/daftpunktocat-thomas.gif =300)
  =>  <img src="https://octodex.github.com/images/daftpunktocat-thomas.gif" alt="Funky octocat" title="" width="300" height="" />

![Funky octocat](https://octodex.github.com/images/daftpunktocat-thomas.gif =x300)
  =>  <img src="https://octodex.github.com/images/daftpunktocat-thomas.gif" alt="Funky octocat" title="" width="" height="300" />

![Funky octocat](https://octodex.github.com/images/daftpunktocat-thomas.gif =10%x25%)
  =>  <img src="https://octodex.github.com/images/daftpunktocat-thomas.gif" alt="Funky octocat" title="" width="10%" height="25%" />
```

### Snippet

```javascript
userCustom.onPagedownConfigure = function(editor) {
	editor.getConverter().hooks.chain('preConversion', function(markdown){
		return markdown.replace(/!\[([^\]]+)\]\(((?:https?|ftp):\/\/(?:-\.)?(?:[^\s\/?\.#-]+\.?)+(?:\/[^\s]*)?)(?:\s+)(?:"([^"]*)")?(?:\s*=(\d+%?)?(?:x(\d+%?))?)\)/ig,'<img src="$2" alt="$1" title="$3" width="$4" height="$5" />');
	});
};
```
The URL regex used is the one by @imme_emmosol, found [here](https://mathiasbynens.be/demo/url-regex).

### Slightly more readable snippet

```javascript
userCustom.onPagedownConfigure = function(editor) {
        // Regex parts
        var url = '((?:https?|ftp):\\/\\/(?:-\\.)?(?:[^\\s\\/?\\.#-]+\\.?)+(?:\\/[^\\s]*)?)',
            title = '(?:"([^"]*)")?',
            width = '(\\d+%?)?',
            height = '(?:x(\\d+%?))?',
            dimensions = '(?:\\s*=' + width + height + ')',

        // Image syntax parts
            imageStartSymbol = '!',
            imageAltText = '\\[([^\\]]+)\\]',
            imageSpecs = '\\(' + url + '(?:\\s+)' + title + dimensions + '\\)';

        console.info(imageStartSymbol + imageAltText + imageSpecs);

        var image = new RegExp(imageStartSymbol + imageAltText + imageSpecs, 'ig');

	editor.getConverter().hooks.chain('preConversion', function(markdown){
		return markdown.replace(image,'<img src="$2" alt="$1" title="$3" width="$4" height="$5" />');
	});
};
```