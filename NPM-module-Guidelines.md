
Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Working Hasta aquí.

<br>
<br>

## Tree

Un ejemplo de estructura de carpetas (por perfilar).

```
.
+-- _dist
+-- _src
|   +-- _js
|   +-- _css
+-- _sandbox
|   +-- _example
|       +-- _img
|       +-- _dist
|       +-- _src
|           +-- _js
|           +-- _css
|       +-- example.html
+-- .gitignore
+-- .npmignore
+-- workflow.js
+-- package.json
```

<br>

## NPM tags

stable, beta, dev, canary.


<br>

## Git workflow

Ramas: igual que un proyecto
Tags: equivale a la versión de NPM


<br>

## Working with ES6 modules

By default `browserify` does not transform files in the `node_modules` folder. This is the default browserify behavior.

A possible solution is to add:

```js
{
  "browserify": {
    "transform": ["babelify"]
  }
}
```

to the root of all your modules `package.json` that you want to be transformed. If you'd like to specify options then you can use:

```js
{
  "browserify": {
    "transform": [["babelify", { "presets": ["es2015"] }]]
  }
}
```

Another solution (proceed with caution!) is to run babelify as a [global](https://github.com/browserify/browserify#btransformtr-opts) transform. Use the babel [`ignore` option](http://babeljs.io/docs/usage/api/) to narrow the number of files transformed:

```js
browserify().transform("babelify", {
  global: true,
  ignore: /\/node_modules\/(?!app\/)/
});
```

The above example will result in a transform that also includes the app module in `node_modules`: the `global` flag transform all files, and the `ignore` regular expression then excludes all those in the `node_modules` directory except those that are in `node_modules/app` (since `?!` will match if the given suffix is absent).


<br>

## Politica de autores

Los autores serán nominales, aquel que cree el paquete y lo vaya a mantener pondrá su nombre. Siempre se puede poner a WAM como autor si se cree necesario.