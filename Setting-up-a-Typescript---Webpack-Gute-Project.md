# Pre-requisties

* npm (and hence Node)

# Steps

## Initialise NPM for project

Create a directory and run:

`npm init`

Fill in the prompted information to initialise the package.json for the project.

## Install typescript and webpack

`npm install ts-loader typescript webpack webpack-cli webpack-dev-server`

## Create a folder structure

Create folders for the source and output so it looks like this:

```
/
   /src
   /dist
       /assets
```

## Add configuration files ##

You'll need a development and production version of the webpack configuration file. The development should be called ```webpack.config.js``` and look like this:

```
const path = require('path');

module.exports = {
  mode: 'development',
  entry: './src/index.ts',
  module: {
    rules: [
      { 
        test: /\.tsx?$/,
        use: 'ts-loader',
        exclude: /node_modules/,
      },
    ],
  },
  resolve: {
    extensions: ['.tsx', '.ts', '.js'],
  },
  devtool: 'inline-source-map',
  devServer: {
    contentBase: './dist',
  },
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  }
};
```

The production one should be called ```webpack.config.prod.js``` and should be a copy of the development one with the with the following line removed:

```
  mode: 'development',
```

Finally you'll need a typescript config at ```tsconfig.json```. This is what I use:

```
{
  "compilerOptions": {
    "target": "es5",
    "module": "commonjs",
    "outDir": "./dist",
    "strict": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "**/__tests__/*"]
}
```

## Configure builds scripts ##

Modify your package.json to include scripts for building the typescript and testing. Change the following section:

```
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
},
```

To the following: 

```
"scripts": {
    "start": "webpack serve --open --port 9000",
    "build": "webpack --watch",
    "release": "webpack --config webpack.config.prod.js"}
},
```

# Next Steps

At this point you should be able to run the following at the command line:

```
npm run build
```

Which should result in an error that `src/index.ts doesn't` exist yet. Now its time to start coding. 

There's an example at: https://github.com/kevglass/gute-test to follow for the code. Expect some sort of tutorial soon.