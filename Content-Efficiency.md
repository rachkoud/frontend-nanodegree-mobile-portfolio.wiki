To provide better performance, we can minify the content and get a site that will render faster and have a better pageSpeed score.

### Images
We must reduce the images size, so I tried to use the plugin [gulp-image-optimization](https://www.npmjs.com/package/gulp-image-optimization) but the results were not great : 

```javascript
// Images optimized with gulp-image-optimization didn't help to remove the image optimization warning from the pageSpeed
gulp.src(paths.images, {cwd: bases.app})
    .pipe(imageop({
        optimizationLevel: 7,
        progressive: true,
        max: 50,
        interlaced: true
    })).pipe(gulp.dest(bases.dist)).on('end', cb).on('error', cb);
```

So I used lossy compression tools [JPEGMini (jpg)](http://www.jpegmini.com/) and [ImageAlpha (png)](http://pngmini.com/) which (slightly) lowers image quality and used [ImageOptim](https://imageoptim.com/) which is lossless, it compresses image files without changing pixels. I placed the optimized images in app/allImagesOptimizedWithJPEGMiniAndImageAlpha and created a thumbnail of pizzeria.jpg because we only display a 100x75 thumbnail of the pizzeria. The optimized files are copied in dist : 

```javascript

// Optimize images
gulp.task('images-optimization', ['clean'], function(cb) {
    // Copy image optimized by JPEGMini (jpg) and ImageAlpha (png)
    gulp.src(paths.imagesOptimizedWithJPEGMiniAndImageAlpha, {cwd: bases.app})
        .pipe(gulp.dest(bases.dist)).on('end', cb).on('error', cb);
});
```

### Scripts Minification
Scripts are minified with [gulp-uglify](https://www.npmjs.com/package/gulp-uglify) : 

```javascript
// Uglify scripts
gulp.task('uglify-scripts', ['clean'], function() {
    gulp.src(paths.scripts, {cwd: bases.app})
        .pipe(uglify())
        .pipe(gulp.dest(bases.dist));
});
```

### CSS Minification
CSS are minified with [gulp-minify-css](https://www.npmjs.com/package/gulp-minify-css) : 

```javascript
// Minify styles
gulp.task('minify-css', ['clean'], function() {
    gulp.src(paths.styles, {cwd: bases.app})
        .pipe(minifyCSS())
        .pipe(gulp.dest(bases.dist))
});
```

### HTML Minification
And finally, the HTML is minified with [gulp-minify-html](https://www.npmjs.com/package/gulp-minify-html) : 

```javascript
gulp.task('minify-html', ['inline-js-and-css'], function () {
    gulp.src(paths.html, {cwd: bases.dist})
        .pipe(minifyHtml())
        .pipe(gulp.dest(bases.dist));
});
```