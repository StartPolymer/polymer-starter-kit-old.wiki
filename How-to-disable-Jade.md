# How to disable Jade

## Generate HTML files

```sh
./node_modules/gulp-jade/node_modules/.bin/jade app/index.jade --pretty
./node_modules/gulp-jade/node_modules/.bin/jade app/elements --pretty
```

## Disable Jade

### Comment out Jade task in `gulpfile.js`

```diff
gulp.task('serve', [
-    'jade',
+//    'jade',
```

```diff
gulp.task('default', ['clean'], function (cb) {
  require('run-sequence')(
-    'jade',
+//    'jade',
```

### Change `path` in copy task `gulp/tasks/copy.js`

```diff
-var path = '.tmp'; // '.tmp' for Jade, 'app' for disabled Jade
+var path = 'app'; // '.tmp' for Jade, 'app' for disabled Jade
```

### Comment out `gulp.watch` in `gulp/tasks/serve.js`

```diff
-gulp.watch('app/**/*.{jade,md}', ['jade', reload]);
+//gulp.watch('app/**/*.{jade,md}', ['jade', reload]);
```