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