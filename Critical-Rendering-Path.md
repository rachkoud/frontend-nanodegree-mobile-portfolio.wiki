### Number of Critical Resources

1. `Index.html`
2. The font CSS is a critical resource `<link href="//fonts.googleapis.com/css?family=Open+Sans:400,700" rel="stylesheet">`, it defines multiples Open Sans resources, but in index.html only 2 fonts resources are used [More information here](https://docs.google.com/presentation/d/10QJ_GABjwzfwUb5DZ3DULdv82k74QdPArkovYJZ-glc/present?slide=id.g3872ee805_0240) : 
3. `http://fonts.gstatic.com/s/opensans/v10/k3k702ZOKiLJc3WVjuplzBampu5_7CjHW5spxoeN3Vs.woff2`
4. `http://fonts.gstatic.com/s/opensans/v10/cJZKeOuBrn4kERxqtaUH3ZBw1xU1rKptJj_0jans920.woff2`
5. `<link href="css/style.css" rel="stylesheet">`
6. `<link href="css/print.css" rel="stylesheet">`

But this async script is not a critical resources, it doesn't block the rendering :

* `<script async src="js/perfmatters.js"></script>` 

And in this exercise, we don't use google analytics `<script src="http://www.google-analytics.com/analytics.js"></script>`, so I commented it out (but it was a critical resource).

So we have critical 7 resources.

### Critical Resources Path Length : 

The minimum CRP Length is 3 because the critical CSS, JS and fonts resources can be downloaded in parallel. That's 1 RTT for the HTML, 1 RTT for the rest of the resources (CSS and JS) and 1 RTT for the fonts, making the minimum CRP Length 3.

### We must reduce the number of critical resources

By default the browser assumes that each specified style sheet is render blocking. However, we can tell the browser when the style sheet should be applied by adding a media attribute with the media query. So we can add the attribute media=print to tell the browser that this style sheet is only used for printing. The browser still downloads both style sheets, but it wouldn't block rendering on print.css.

`<link href="css/print.css" rel="stylesheet" media="print">`




