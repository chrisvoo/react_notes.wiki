A modern build pipeline typically consists of:
 * A package manager, such as [Yarn](https://yarnpkg.com/en/) or [npm](https://www.npmjs.com/). It lets you take advantage of a vast ecosystem of third-party packages, and easily install or update them.
 * A bundler, such as [webpack](https://webpack.github.io/) or [Browserify](http://browserify.org/). It lets you write modular code and bundle it together into small packages to optimize load time.
 * A compiler such as [Babel](https://babeljs.io/). It lets you write modern JavaScript code that still works in older browsers and  to let you use [ES6](http://es6-features.org/#Constants) and [JSX](https://facebook.github.io/react/docs/jsx-in-depth.html) in your JavaScript code. It's better to install it locally in your project, for dependency indipendece: `npm install --save-dev babel-cli`. You can create a configuraion file [.babelrc](http://babeljs.io/docs/usage/babelrc/) ([npm install babel-preset-env --save-dev](https://babeljs.io/docs/plugins/preset-env/))

To use React in a Node project, just create a package.json and save it with:

    npm init 
    npm install --save react react-dom

Adds this portion of code inside package.json for building with npm: 

    "scripts": {
      "build": "babel src -d lib"
    }

and then `npm run build` will execute babel. The command inside scripts tell babel to compile js sources inside `src` directory and to output all results in `lib` directory. Example using [es2015](https://babeljs.io/docs/plugins/preset-es2015/) preset:

```bash
    $ echo 'console.log([1, 2, 3].map(n => n + 1))' > index.js
    $ ./node_modules/.bin/babel index.js 
    "use strict";
    console.log([1, 2, 3].map(function (n) {
      return n + 1;
    }));
```

## create-react-app

    npm install -g create-react-app
    create-react-app hello-world
    cd hello-world

Inside that directory, you can run several commands:
 * `npm start`: starts the development server.
 * `npm run build`: bundles the app into static files for production.
 * `npm test`: starts the test runner.
 * `npm run eject`: removes this tool and copies build dependencies, configuration files 
   and scripts into the app directory. If you do this, you can’t go back!

As soon as you save `App.js`, every updates it's rendered in your browser without the need to reload the page or restarting the server.