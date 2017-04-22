A modern build pipeline typically consists of:
 * A package manager, such as [Yarn](https://yarnpkg.com/en/) or [npm](https://www.npmjs.com/). It lets you take advantage of a vast ecosystem of third-party packages, and easily install or update them.
 * A bundler, such as [webpack](https://webpack.github.io/) or [Browserify](http://browserify.org/). It lets you write modular code and bundle it together into small packages to optimize load time.
 * A compiler such as [Babel](https://babeljs.io/). It lets you write modern JavaScript code that still works in older browsers and  to let you use [ES6](http://es6-features.org/#Constants) and [JSX](https://facebook.github.io/react/docs/jsx-in-depth.html) in your JavaScript code.

To use it in a Node project, just create a package.json and save it with:

    npm init 
    npm install --save react react-dom

