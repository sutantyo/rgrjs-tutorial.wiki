## nvm, Node, and Express

The easiest way to install node.js is by using [nvm (node version manager)]
(https://github.com/creationix/nvm). To install or update nvm, use
```
  curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.30.2/install.sh | bash
```
and refer to the Github page if there are any problems.
Once nvm is installed, then to install the latest stable version of node, type
```
  nvm install node
```
You can also use ``nvm ls-remote`` to find which versions are available. You can have multiple versions installed and switch between them using the command ``nvm use``. It is also possible to provide
aliases for different versions, for example
```
  nvm alias old v4.0.0 
```
means we can write ``nvm use old`` instead of ``nvm use v4.0.0`` to make that version the default node versuib for the current shell. The alias ``default`` is used to specify the default version to be used on any new shell, and the usual practise is to write
``` 
  nvm alias default node
```
since ``node`` always 'points' to the latest version.

### Starting with node

If you haven't already, then now is probably a good idea to set up a git repository and set the local folder to house the files locally. My preferred method is to create a repo on github.com and then clone that locally, adding the ``.gitignore`` afterwards.

To start a node project, run ``npm init``, which will create a package.json. This json file contains all the dependencies that are needed for the project, and to make the project run in another machine, you simply need to call ``npm install`` to install all these dependencies on the machine. For example, to install express, we write
```
  npm install --save express
```
The ``--save`` options store this dependency in ``package.json``. It was also recommended that if you want to start fresh, you should delete the node_modules folder and do another round of npm install. The other commonly used option is ``-g`` for global. Packages installed globally are available via the command line, whereas if it's not, you need to supply the path to the binary (it is in ``node_modules/.bin``).

### Babel

We are going to use Babel so that we can write using ES2015 (ES6) javascript syntax. 
The ES6 syntax is currently not supported by modern browsers, 
so our source code needs to be transpiled first into ES2015, and this is where Babel comes in. 
You can read more about ES2015 [on Babel's webpage](https://babeljs.io/docs/learn-es2015/).

The Babel library is split into numerous packages, and we are going to be using a few. Some of these packages may have dependencies that we'll cover later (react, for example). Here is the list:
```
  npm install --save babel babel-core babel-loader
  npm install --save babel-preset-react babel-preset-es2015
  npm install -g babel-cli
```
``babel-cli`` gives us ``babel-node``, which is simply ``node`` with babel enabled (plain ``node`` won't work
because we are using ES2015 syntax). Note that, YOU SHOULD NOT USE ``babel-node`` IN PRODUCTION. 
You can read [this discussion on stack overflow](http://stackoverflow.com/questions/30773756/is-it-okay-to-use-babel-node-in-production) once you get to that stage.

## nodemon and package.json

While ``babel-node`` is used to start the web-server (read on the first few paragraph of [Express](Express) for more info), every time changes are made on the base code, you need to restart the server for the changes to take place. You can however install the ``nodemon`` package to automate this:
```
  npm install -g nodemon
```
In the default ``package.json``, there is the option ``"main" : "index.js"``, which sets ``index.js`` as the file to be run to start the server. If you run ``nodemon``, it will call ``node index.js`` and automatically restart it whenever ``index.js`` is modified. An even better option is to add a script option inside ``package.json``
```
  "scripts" : { "start" : "babel-node --presets es2015 server.js" }
```
and removing the ``"main"`` option. ``nodemon`` will then run the 'start' script when it is called.


## React and Webpack

I wrote a [quick start guide here](React) for React, but
you can always get more information from [the main site](https://facebook.github.io/react/).
We will also be using Webpack to make life easier when it comes to code organisation.
Webpack is a module bundler, i.e. it allows you to organise your code in modules, which is very useful when 
writing React code (since each component is one file). [You can read more about it here.](http://webpack.github.io/docs/motivation.html) 

First, install these two components
```js
  npm install --save-dev -g webpack
  npm install --save react react-dom
```
then add the following webpack.config.js in the project root folder
```js
module.exports = {
  entry: "<js entry point, for example ./public/js/start.jsx>",
  output: {
    path: __dirname + "<output folder, e.g. /public/js>",
    filename: "bundle.js" // default output filename
  },
  resolve: {
    extensions: ['','.js','.jsx']
  },
  module: {
    loaders: [
      { test: /\.js[x]?$/,
        exclude: /node_modules/,
        loader: "babel-loader",
        query: { presets: ['react','es2015'] }
    }]
  }
};
```
The default output name is bundle.js, which needs to be linked
from the main html page i.e. ``<script src=path_to/bundle.js></script>``. 
The loader is a preprocessor for your files before they get bundled, and in this case, we're using
the Babel loader since we are going to write our React files in ES2015. The test option let the loader
know what files to be preprocessed (which in our case will be the js and jsx files).

In package.json, you also need to add react preset, i.e.
```js
"scripts": { "start": "babel-node --presets react,es2015 server.js" }
```