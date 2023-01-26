# Introduction
Explain every topic of babel, its power and what it can do exactly, and how to use it efficiently

## Definition
Babel is a toolchain that is mainly used to convert ECMAScript 2015+ code into a backwards-compatible version of JavaScript in current and older browsers or environments. Here are the main things Babel can do for you:

## how to use
either we install `@babel/cli` with set of configuration inside `.babelrc` or using `babel.config.js` 

you can install the cli and run the transformation

```shell
npm install --save-dev @babel/core @babel/cli

./node_modules/.bin/babel src --out-dir lib
```

## plugins and presets
plugin in babel is a small javascript programs that instruct babel on how to transform the javascript code to a backward compatible versions that works on older browser,
for example use this plugin `@babel/plugin-transform-arrow-functions` in order to transform

This
```js
const func = () => console.log('');
```

to This
```js
var fn = function fn() {
  console.log('')
};
```

but when you want to add a lot of plugins to transform a lot of features to its native code that's compatible with older browser versions, then we use a `preset` which is set of predefined plugins that instruct babel to transform our javascript code

babel has a great set of plugins under a preset called `@babel/preset-env`

***Note: preset also can be configured***

Example:

```JSON
{
  "presets": [
    [
      "@babel/preset-env",
      {
        "targets": {
          "edge": "17",
          "firefox": "60",
          "chrome": "67",
          "safari": "11.1"
        }
      }
    ]
  ]
}
```

***

## Topics

### Polyfill
Polyfill is the piece of code that can be used in order to let the new features to be used in old browsers,
When you use Babel to transpile your code, it will automatically include polyfills for certain features, such as `Promise` or `Object.assign`, so that your code can run in older browsers.
You can also include specific polyfills for specific features by installing the required package and importing it in your code. For example, you can use the core-js package to include polyfills for features such as `Array.from` or `Symbol`.

Example

```js
npm install --save core-js

import 'core-js/es/map';
import 'core-js/es/set';
```

This way, you can use features such as Map and Set in older browsers that do not support them natively.

ofcourse this will work if you don't transpile your code

