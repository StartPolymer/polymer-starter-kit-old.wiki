# Template engines

## Nunjucks

### Install dependencies

```sh
npm install --save-dev gulp-nunjucks-render
```

### Generate HTML files from Jade

```sh
./node_modules/gulp-jade/node_modules/.bin/jade app/index.jade --pretty
./node_modules/gulp-jade/node_modules/.bin/jade app/elements --pretty
```

### Create a `nunjucks` task to `gulp/tasks/views-nunjucks.js`

```js
'use strict';

module.exports = function (gulp, plugins, config) { return function () {
  plugins.nunjucksRender.nunjucks.configure(['app/']);

  return require('merge-stream')(
    gulp.src('app/*.html')
      .pipe(plugins.nunjucksRender())
      .pipe(gulp.dest('.tmp')),

    gulp.src('app/elements/**/*.html')
      .pipe(plugins.nunjucksRender())
      .pipe(gulp.dest('.tmp/elements'))
  );
};};
```

### Edit `views` task in `gulpfile.js`

```diff
-gulp.task('views', getTask('views-jade'));
+gulp.task('views', getTask('views-nunjucks'));
```

### Edit `serve` task in `gulp/tasks/serve.js`

```diff
-gulp.watch('app/**/*.{jade,md}', ['views', reload]);
+gulp.watch('app/**/*.html', ['views', reload]);
```

### Edit `wiredep` task in `gulp/tasks/wiredep.js`

```diff
-gulp.src('app/layouts/*.jade')
+gulp.src('app/layouts/*.html')
```