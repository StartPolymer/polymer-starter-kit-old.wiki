# How to disable Jade

## Generate HTML files from Jade

```sh
./node_modules/gulp-jade/node_modules/.bin/jade app/index.jade --pretty
./node_modules/gulp-jade/node_modules/.bin/jade app/elements --pretty
```

## Disable Jade

### Comment out `views` task in `gulpfile.js`

```diff
gulp.task('serve', [
-    'views',
+//    'views',
```

```diff
gulp.task('default', ['clean'], function (cb) {
  require('run-sequence')(
-    'views',
+//    'views',
```

### Change `rootDir` in `copy` task `gulp/tasks/copy.js`

```diff
-var rootDir = '.tmp'; // '.tmp' for Jade, 'app' for disabled Jade
+var rootDir = 'app'; // '.tmp' for Jade, 'app' for disabled Jade
```

### Comment out `gulp.watch` in `gulp/tasks/serve.js`

```diff
-gulp.watch('app/**/*.{jade,md}', ['views', reload]);
+//gulp.watch('app/**/*.{jade,md}', ['views', reload]);
```

### Change path for HTML in `wiredep` task `gulp/tasks/wiredep.js`

```diff
-gulp.src('app/layouts/*.jade')
+gulp.src('app/*.html')
```