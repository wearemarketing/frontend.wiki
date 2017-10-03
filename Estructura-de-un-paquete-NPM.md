## Trabajando con ES6 en módulos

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

Otra posible solución (¡Procede con cautela!) es lanzar `babelify` como una transformación [global](https://github.com/browserify/browserify#btransformtr-opts). Usando la opción `ignore` podemos reducir el número de archivos transformados:

```
browserify().transform("babelify", {
  global: true,
  ignore: /\/node_modules\/(?!app\/)/
});
```

Este ejemplo muestra como podemos incluir el módulo `app` en `node_modules`. El flag `global` transforma todos los archivos y la expresión regular de `ignore` excluye todos los archivos dentro de `node_modules`excepto aquellos que están en `node_modules/app` (ya que `?!` buscará si el sufijo está ausente).