## Trabajando con ES6

Por defecto `browserify` no transforma los archivos en la carpeta `node_modules`. Esta es la configuración por defecto del módulo. 

Una posible solución es añadir 

```
{
  "browserify": {
    "transform": ["babelify"]
  }
}
```

En la raíz del `package.json` de todos los plugins que hagamos y queramos que se transpile el código. Si queremos, podemos especificar opciones en el código. Entonces podemos usar:

```
{
  "browserify": {
    "transform": [["babelify", { "presets": ["es2015"] }]]
  }
}
```

