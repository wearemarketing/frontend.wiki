# Configuración inicial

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

