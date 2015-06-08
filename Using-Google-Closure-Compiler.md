Google Closure Compiler is 2x faster than Uglify in standard mode. It also produces slightly smaller file - 102/365 compared to 103/380 (gzipped size, size).

In case you love Java and are not afraid of depending on its runtime, you can safely give the below code a go!

```
npm install --save google-closure-compiler gulp-closure-compiler
```

```js
var closureCompiler = require('gulp-closure-compiler');
 
gulp.task('build-webpack', [args.production ? 'build-webpack-production' : 'build-webpack-dev']);
gulp.task('closure', function() {
  return gulp.src('build/app.js')
    .pipe(closureCompiler({
      compilerPath: 'node_modules/google-closure-compiler/compiler.jar',
      fileName: 'app.js',
      compilerFlags: {
        'compilation_level': 'SIMPLE',
        'language_in': 'ECMASCRIPT5',
        'output_wrapper': '(function(){%output%}).call(window);',
        'warning_level': 'QUIET'
      }
    }))
    .pipe(gulp.dest('build'))
})
 
//gulp.task('build', ['build-webpack']);
 
gulp.task('build', function(done) {
  runSequence('build-webpack', 'closure', done);
});
```