## NVM, Node, and Express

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

The Babel library is split into numerous packages, and we are going to be using a few. Some of these packages may have dependencies that we'll cover later (webpack for one). Here is the list:
```
  npm install --save babel babel-core
  npm install --save react react-dom
  npm install --save babel-preset-react babel-preset-es2015
  npm install -g babel-cli
```
``babel-cli`` gives us ``babel-node``, which is simply ``node`` with babel enabled (plain ``node`` won't work
because we are using ES2015 syntax). Note that, YOU SHOULD NOT USE ``babel-node`` IN PRODUCTION. 
You can read [this discussion on stack overflow](http://stackoverflow.com/questions/30773756/is-it-okay-to-use-babel-node-in-production) once you get to that stage.

## Webpack and Bab

## React