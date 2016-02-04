Express is a 'small' web-framework for node.js, in that, you can get started with a minimal set of features, but you can add more and more features to your project as you go along. At this point, I assume that the project has been set up as per the instructions in [Setting up](Setting up).

Here is the hello-word example:
```js
  import express from 'express';
  let app = express();

  app.get('/', (req,res) => res.send('Hello world!'));

  app.listen(3000);
```
The command to start the server is
```
  babel-node --presets es2015 server.js
```

A more common setup is to have a public folder and then serve the files from that folder:

```js
  app.use(express.static('public'));
```