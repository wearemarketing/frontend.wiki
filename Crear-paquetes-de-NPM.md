# Configuración previa

Partimos del supuesto de que ya tenemos creado un [repo de git](https://bitbucket.org/wearemarketing/) y [configurado el servidor privado de npm](https://github.com/wearemarketing/frontend/wiki/Private-NPM). Es importante que el `registry` enfoque a nuestro servidor privado.

## Autor

Teniendo esto, lo siguiente que tenemos que hacer es decirle a npm quienes somos:

```
$ npm set init.author.name “Mr. Potato”
$ npm set init.author.email “mpotato@wearemarketing.com”
$ npm set init.author.url “http://www.wearemarketing.com"
```

## Login

Si no estamos logueados en nuestro servidor de npm, tenemos que loguearnos con nuestro  **username**, **password** y **email**:

```
$ npm login
```

<br>


# Gestionar un paquete

Una vez configurado todo podemos entrar en materia.

## Inicializar un nuevo paquete

Cuando creamos un nuevo módulo, lo primero que queremos hacer es crear nuestro archivo `package.json`. 

```
$ npm init
```

Nos empezará a preguntar bastantes cosas que debemos ir contestando. Como mínimo tenemos que definir el `nombre` y la `versión`, también es recomendable definir el campo `main`, que apunta al js final. 



## Publicar un paquete

Para publicar un paquete, tenemos que lanzar el siguiente comando:

```
$ npm publish
```


## Actualizar un paquete

Para actualizar un paquete, lo que tenemos que hacer es actualizar el número de versión y luego volver a publicar.

```
$ npm version <new_version>
$ npm publish
```

Podemos listar todas las versiones de un paquete para poder tener un histórico. En [este enlace](http://willi.am/blog/2015/07/17/viewing-all-versions-of-an-npm-package-including-pre-release/) podemos encontrar más información al respecto.


## Actualizar versión de NPM y de git en paralelo

Podemos mantener un registro de nuestras versiones en git. Para ello, cuando tengamos el repositorio `up to date` lo que tendremos que hacer es actualizar el paquete como de costumbre (punto anterior). Al cambiar la versión de npm, el comando también ejecuta el comando `git tag v1.2.0 -am 1.2.0`, con lo que tagguea el repositorio. Lo único que tenemos que hacer es hacer push de los tags.

```
$ git push origin --tags
```

## Usar y trabajar con tags

Para añadir una versión especifica a alguno de tus paquetes puedes usar: 

```
$ npm dist-tag add <pkg>@<version> [<tag>]
```

Por defecto `npm publish` taguea los paquetes con **latest**. Para añadir un tag especifico podemos usar:

```
$ npm publish --tag <tag>
```

Para saber cuales son las últimas versiones de cada uno de los tags asociados a un paquete podemos ejecutar:

```
$ npm dist-tag ls [<pkg>]
```

Y si lo que queremos es quitar un tag en concreto tenemos que usar el siguiente comando:

```
$ npm dist-tag rm <pkg> <tag>
```


<br>


***

# Documentación extra

* https://docs.npmjs.com/cli/init
* https://docs.npmjs.com/getting-started/creating-node-modules
* https://docs.npmjs.com/getting-started/publishing-npm-packages
* https://docs.npmjs.com/getting-started/using-tags
* https://medium.com/@jdaudier/how-to-create-and-publish-your-first-node-js-module-444e7585b738
* https://quickleft.com/blog/creating-and-publishing-a-node-js-module/
 