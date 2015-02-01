### Number of Critical Resources

1. `Index.html`
2. The font CSS is a critical resource `<link href="//fonts.googleapis.com/css?family=Open+Sans:400,700" rel="stylesheet">`, it defines multiples Open Sans resources, but in index.html only 2 fonts resources are used [More information here](https://docs.google.com/presentation/d/10QJ_GABjwzfwUb5DZ3DULdv82k74QdPArkovYJZ-glc/present?slide=id.g3872ee805_0240) : 
3. `http://fonts.gstatic.com/s/opensans/v10/k3k702ZOKiLJc3WVjuplzBampu5_7CjHW5spxoeN3Vs.woff2`
4. `http://fonts.gstatic.com/s/opensans/v10/cJZKeOuBrn4kERxqtaUH3ZBw1xU1rKptJj_0jans920.woff2`
5. `<link href="css/style.css" rel="stylesheet">`
6. `<link href="css/print.css" rel="stylesheet">`

But this ascript is not a critical resources, it doesn't block the rendering because it has the async and is binded to the onload event (on the timeline, we can see that the style is not recalculated when perfmatters.js is downloaded) :

* `<script async src="js/perfmatters.js"></script>` 

And in this exercise, we don't use google analytics `<script src="http://www.google-analytics.com/analytics.js"></script>`, so I commented it out (but it was a critical resource).

So we have 6 critical resources.

### Critical Resources Path Length : 

The minimum CRP Length is 3 because the critical CSS, JS and fonts resources can be downloaded in parallel. That's 1 RTT for the HTML, 1 RTT for the rest of the resources (CSS and JS) and 1 RTT for the fonts, making the minimum CRP Length 3.

### We must reduce the number of critical resources

**Media queries**

By default the browser assumes that each specified style sheet is render blocking. However, we can tell the browser when the style sheet should be applied by adding a media attribute with the media query. So we can add the attribute media=print to tell the browser that this style sheet is only used for printing. The browser still downloads both style sheets, but it wouldn't block rendering on print.css.

`<link href="css/print.css" rel="stylesheet" media="print">`

**Inline JS and CSS**

In this exercise we can inline these scripts : 

1. `<link href="css/style.css" rel="stylesheet">`
1. `<script async src="js/perfmatters.js"></script>` (even if it's not blocking, we can inline it).

I used [gulp-inline-source](https://www.npmjs.com/package/gulp-inline-source) : 

```javascript
// Inline javascript and css with attribute inline
gulp.task('inline-js-and-css', ['clean', 'minify-css', 'uglify-scripts'], function () {
    return gulp.src(paths.inlineSources, {cwd: bases.app})
        .pipe(inlinesource())
        .pipe(gulp.dest(bases.dist));
});
```

And the attribute inline has been added : 

```HTML
<link inline rel="stylesheet" href="css/style.css">
<script inline src="js/perfmatters.js"></script>
```

**Fonts**

The font is also rendering blocking, [this google presentation](https://docs.google.com/presentation/d/10QJ_GABjwzfwUb5DZ3DULdv82k74QdPArkovYJZ-glc/present?slide=id.g3872ee805_0240) explains why. I've tried to used a the base64 solution : 

```CSS
/* inline Open Sans font to reduce the critical resources and unblock rendering */

/* latin */
@font-face {
  font-family: 'Open Sans';
  font-style: normal;
  font-weight: 400;
  src: url(data:application/font-woff;charset=utf-8;base64,encodedFont...) format('woff2');
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+02C6, U+02DA, U+02DC, U+2000-206F, U+2074, U+20AC, U+2212, U+2215, U+E0FF, U+EFFD, U+F000;
}

/* latin */
@font-face {
  font-family: 'Open Sans';
  font-style: normal;
  font-weight: 700;
  src: url(data:application/font-woff;charset=utf-8;base64,encodedFont...) format('woff2');
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+02C6, U+02DA, U+02DC, U+2000-206F, U+2074, U+20AC, U+2212, U+2215, U+E0FF, U+EFFD, U+F000;
}
```

But index.html was too large and I get a pageSpeed warning, so I used the second technique : 

```HTML
<script type="text/javascript">
  // We load the font type the font API
  // More information here : https://docs.google.com/presentation/d/10QJ_GABjwzfwUb5DZ3DULdv82k74QdPArkovYJZ-glc/present?slide=id.g3872ee805_0240

  var openSans = new FontFace("Open Sans", "url(/fonts/OpenSans.woff2)", {
    style: 'normal', unicodeRange: 'U+0000-00FF, U+0131, U+0152-0153, U+02C6, U+02DA, U+02DC, U+2000-206F, U+2074, U+20AC, U+2212, U+2215, U+E0FF, U+EFFD, U+F000', weight: '400'
  });

  var openSansBold = new FontFace("Open Sans Bold", "url(/fonts/OpenSansBold.woff2)", {
    style: 'normal', unicodeRange: 'U+0000-00FF, U+0131, U+0152-0153, U+02C6, U+02DA, U+02DC, U+2000-206F, U+2074, U+20AC, U+2212, U+2215, U+E0FF, U+EFFD, U+F000', weight: '700'
  });

  openSans.load().then(function (loadedFace) {
    document.fonts.add(loadedFace);
  });

  openSansBold.load().then(function (loadedFace) {
    document.fonts.add(loadedFace);
  });
</script>
```

Which removed the pageWarning and force to load the font directly.

**So now the number of critical resources is 1, index.html and 1 for the critical resources path length, index.html**