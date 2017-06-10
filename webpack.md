## Webpack
* Javascript module bundler
* other compititor
 - CommonJS - Synchronous Require - Browserify, NodeJs
 - AMD - Asynchronous Reqiure - requriejs


## Installing 
* npm install webpack -g


* webpack ./src/app.js ./dist/app.bundle.js
* webpack ./src/app.js ./dist/app.bundle.js -p //-p: production
* webpack ./src/app.js ./dist/app.bundle.js -w //-w: watch mode

## webpack.config.js
```
var debug = process.env.NODE_ENV != "production";
var webpack = require('webpack');
module.exports = {
  context: path.resolve(__dirname, '/app'),
  devtool: debug ? 'inline-sourcemap' : null,
  entry: './src/app.js',
  output: {
    path: path.resolve(__dirname, 'js'),
    filename: './dist/app.min.js'
  },
  plugin: debug ? [] : [
    new webpack.optimize.DedupePlugin(), //strip out duplicate code
    new webpack.optimize.OccuranceOrderPlugin,
    new webpack.optimize.UglifyJsPlugin({ mangle: false, sourcemap: false})
  ]
}
```
* package.json
```
"scripts": {
  "dev": "webpack --d --watch"
}
```

## webpack-dev-server
* Its a Nodejs Express server, which uses webpack-dev-middleware to serve bundle
* By default it serves the files from current directory
* webpack-dev-server --content-base app  //serve from given folder
