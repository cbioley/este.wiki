### 1.  download Este somewhere and prepare it
* usually git clone ESTE_REPO_URL
* npm install

### 2.  edit este config files
By default este will build app in este_folder/build but for php app you need to move build files to the public folder. So replace:

```
gulp.task('clean', done => del('build/*', done));
```

to

```
gulp.task('clean', done => del('YOUR_PUBLIC_FOLDER/*', done));
```


do the same in file webpack/constants.js:

```
BUILD_DIR: path.join(ABSOLUTE_BASE, 'build'),
```

to

```
BUILD_DIR: path.join(ABSOLUTE_BASE, 'YOUR_BUILD_FILE'),
```

I also edited gulpfile.babel.js and removed this lines (since I do not need that serve):

```
gulp.task('server-node', bg('node', './src/server'));
```

```
gulp.task('server-nodemon', shell.task(
  // Normalize makes path cross platform.
  path.normalize('node_modules/.bin/nodemon src/server')
));
```

Also I edited this lines and removed **server-node** and **server-nodemon**:

```
gulp.task('server', ['env'], done => {
  if (args.production)
    runSequence('clean', 'build', 'server-node', done);
  else
    runSequence('server-hot', 'server-nodemon', done);
});
```

Then do not forget update url for your api in file src/common/fetch.js:

```
const local = 'http://localhost:8000/';
```

### 3. Include app.js into your HTML

Ok so now when you run command:

```
gulp
```

your app.js file should be accessible on:

```
http://localhost:8080/build/app.js
```

 so include it into your html file:

```
<script src="http://localhost:8080/build/app.js"></script>
```

if you run command:

```
gulp -p
```

then you will find **app-SOME_HASH.js** in your **build folder** - in production you want include that instead some localhost...