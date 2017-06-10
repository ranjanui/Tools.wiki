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

## Component of webpack.config.js
##### **entry**
* Single Entry point
```
//single file
entry: './src/app/index.js'
or
entry: path.join(__dirname, 'src', 'app', 'index.js')
```

* Multiple Entry point
```
entry: {
    app: path.join(__dirname, 'src', 'app', 'app.js'),
    about: path.join(__dirname, 'src', 'about', 'about.js')
  },
  
  output: {
    path: path.join( __dirname, 'dist'),
    filename: '[name].bundle.js'
  }
```

##### **output**
```
output: {
  path: path.join(__dirname, 'dist'),
  filename: 'bundle.js'
}
```
##### context
```
entry: {
    app: path.join(__dirname, 'src', 'app', 'app.js'),
    about: path.join(__dirname, 'src', 'about', 'about.js')
  }
or
context: path.join(__dirname, 'src'),
entry: {
  app: './app/app.js'),
  about: './about/about.js')
},
```

##### resolve
##### module
##### plugin
##### resolve


### Using NPM scripts
* some are built in script eg: start,test - not need to put npm run start, just simply npm start
* if you don't use built in script - you need to use npm run task
```
scripts: {
  'start': 'webpack' //this using global webpack
  'start': 'node_modules/.bin/webpack' //this using local webpack, 
  'start': 'node_modules/.bin/webpack --watch' //watch or -w  // npm start
  'build': 'node_modules/.bin/webpack --watch' //npm run build
} 
```

## loaders

### babel
* npm i -D babel-loader babel-core 
* npm i -D babel-preset-es2015 //correctly transpile 2015 to es5


## webpack-dev-server
* Its a Nodejs Express server, which uses webpack-dev-middleware to serve bundle
* By default it serves the files from current directory
* webpack-dev-server --content-base app  //serve from given folder
```
devServer: {
  contentBase: path.join(__dirname, 'dist'),
  inline: true,
  stats: 'error-only'
}
```

## Hot Module Reloading
## Common Chunk Plugin

# Webpack with css
* npm i -D css-loader, npm i -D style-loader
```
devServer: {
  hot: true
},
module: {
  loaders: [
    {
      test: /\.css$/,
      loader: 'style-loader!css-loader',
    }
  ]
},
plugin: {
  [
    new webpack.HotModuleReplacementPlugin()
  ]
}
```