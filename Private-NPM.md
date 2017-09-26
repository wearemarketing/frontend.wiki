# Paquete

El paquete propuesto es [Verdaccio](http://www.verdaccio.org/). `Verdaccio` es un fork de `sinopia`. Este paquete sirve para crear un proxy para el registro de paquetes privados de ppm, tanto en local como en un servidor privado.


## Puntos fuertes

* Ligero, gratis y sin necesidad de licencias.
* Prometen soporte y ayuda a largo plazo. Heredan sinopia y son bastante activos ( chat room en gitter, responden en GitHub…)
* Compatible con Yarn, docker, ansible, puppet, etc.

# Instalación

## Prerequisites

* Node higher than 4.6.1
* npm or yarn


## Instalando el CLI

`Verdaccio` tiene que instalarse globalmente. Puede instalarse con `npm`:

```
$ npm install --global verdaccio
```

o con `yarn`:

```
$ yarn global add verdaccio
```


## Uso

Para activar el servicio, hay que lanzar el comando:

```
$ verdaccio
```

Este comando nos devolverá el path al archivo de configuración y el url para entrar a la web donde buscar los paquetes.

```
$ verdaccio
  warn --- config file  - /Users/diego/.config/verdaccio/config.yaml
  warn --- http address - http://localhost:4873/ - verdaccio/2.4.0
```

Para más información visitar la sección del [cli del paquete](https://github.com/verdaccio/verdaccio/blob/master/wiki/docker.md).


# Configuración

Para poder usar este servicio hay que cambiar de la configuración el registro remoto de paquetes.

```
$ npm set registry http://localhost:4873/
```

Para volver a la configuración por defecto:

```
$ npm set registry "http://registry.npmjs.org"
```

# Crear usuario

Para poder acceder debemos crear un usuario.

```
$ npm adduser --registry http://localhost:4873
```

Para loguearse:

```
$ npm login
```

En el caso de que se desloguee podemos usar el siguiente comando

```
 $ npm set always-auth true
```
