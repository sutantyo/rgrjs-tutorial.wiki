## NVM, Node, and Express

The easiest way to install node.js is by using [nvm (node version manager)]
(https://github.com/creationix/nvm). To install or update nvm, use
```
  curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.30.2/install.sh | bash
```
and refer to the Github page if there are any problems (there could be some issues.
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

## Webpack and Babel

## React