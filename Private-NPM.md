# Private NPM

En este documento hablamos sobre como poder configurar nuestra máquina para trabajar con nuestro servidor privado de NPM <http://wampkg.wamdev.net:4873/> y todo lo relativo a su instalación y manejo.

Para poder trabajar en remoto sólo es necesaria la configuración y la creación del usuario. Si tenemos algún problema, podemos recurrir al apartado de FAQs, incluso ampliar el apartado. El último bloque de instalación en local no es necesario ya que sólo permite hacer pruebas en local. Sería necesario si se quisiese experimentar a nivel personal.

<br>


## Paquete

El paquete propuesto es [Verdaccio](http://www.verdaccio.org/). `Verdaccio` es un fork de `sinopia`. Este paquete sirve para crear un proxy para el registro de paquetes privados de ppm, tanto en local como en un servidor privado.


### Puntos fuertes

* Ligero, gratis y sin necesidad de licencias.
* Prometen soporte y ayuda a largo plazo. Heredan sinopia y son bastante activos ( chat room en gitter, responden en GitHub…)
* Compatible con Yarn, docker, ansible, puppet, etc.

<br>


## Configuración

Para poder usar este servicio hay que cambiar de la configuración el registro remoto de paquetes.

```sh
$ npm set registry http://wampkg.wamdev.net:4873/
```

Para volver a la configuración por defecto:

```sh
$ npm set registry "http://registry.npmjs.org"
```

<br>



## Usar usuario universal

Para poder acceder debemos loguearse con el usuario universal.

Para loguearse:

```sh
$ npm login
```

En el caso de que se desloguee podemos usar el siguiente comando. Altamente recomendado hacerlo siempre.

```sh
 $ npm set always-auth true
```


## Crear usuario

Este caso es opcional y no recomendable para todos. El usuario universal permite leer y descargar todos los paquetes. Este tipo de usuario específico sirve para poder modificar paquetes. Crear un usuario específico no permite modificar paquetes directamente, este usuario tiene que pertenecer a un grupo de administradores en verdaccio.

Para poder acceder debemos crear un usuario.

```sh
$ npm adduser --registry http://wampkg.wamdev.net:4873/
```

Para loguearse:

```sh
$ npm login
```

En el caso de que se desloguee podemos usar el siguiente comando

```sh
 $ npm set always-auth true
```

<br>



## Interfaz gráfica

Tenemos a nuestra disposición una interfaz gráfica donde podemos ver los paquetes que tenemos disponibles para nuestro usuario y sus readme. solo tenemos que entrar a <http://wampkg.wamdev.net:4873/> y loguearnos para tener acceso a todos los paquetes.




<br>
<br>



***

## FAQS

### El servidor está caido (no puedo ver la interfaz gráfica)
Tendremos que entrar en el ssh y ejecutar `$ verdaccio`. Posiblemente aún no está lanzado el comando bien en el servidor para que no caiga.


<br>
<br>

***

## Instalación en local (solo en caso de querer experimentar, no hace falta hacerlo)

### Prerequisites

* Node higher than 4.6.1
* npm or yarn

<br>


### Instalando el CLI

`Verdaccio` tiene que instalarse globalmente. Puede instalarse con `npm`:

```sh
$ npm install --global verdaccio
```

o con `yarn`:

```sh
$ yarn global add verdaccio
```

<br>


### Uso

Para activar el servicio, hay que lanzar el comando:

```sh
$ verdaccio
```

Este comando nos devolverá el path al archivo de configuración y el url para entrar a la web donde buscar los paquetes.

```sh
$ verdaccio
  warn --- config file  - /Users/diego/.config/verdaccio/config.yaml
  warn --- http address - http://localhost:4873/ - verdaccio/2.4.0
```

Para más información visitar la sección del [cli del paquete](https://github.com/verdaccio/verdaccio/blob/master/wiki/docker.md).



<br>
<br>



***

# Documentación expandida original

### Getting Started

* [Installation](https://github.com/verdaccio/verdaccio/blob/master/wiki/install.md)
* [Command Line](https://github.com/verdaccio/verdaccio/blob/master/wiki/cli.md)
* [Understand the configuration file](https://github.com/verdaccio/verdaccio/blob/master/wiki/config.md)
* [Setting up uplinks](https://github.com/verdaccio/verdaccio/blob/master/wiki/uplinks.md)
* [Packages Access](https://github.com/verdaccio/verdaccio/blob/master/wiki/packages.md)
* [Enable Notifications](https://github.com/verdaccio/verdaccio/blob/master/wiki/notifications.md)
* [Authorization and access](https://github.com/verdaccio/verdaccio/blob/master/wiki/auth.md)
* [Logs](https://github.com/verdaccio/verdaccio/blob/master/wiki/logger.md)
* [Configure the Web](https://github.com/verdaccio/verdaccio/blob/master/wiki/web.md)


### Advanced Configurations

* [SSL Certificates](https://github.com/verdaccio/verdaccio/blob/master/wiki/ssl.md)
* [Installing Plugins](https://github.com/verdaccio/verdaccio/blob/master/wiki/plugins.md)


### Servers

* [Advanced Server Configuration](https://github.com/verdaccio/verdaccio/blob/master/wiki/server.md)
* [Reverse Proxy](https://github.com/verdaccio/verdaccio/blob/master/wiki/reverse-proxy.md)


### DevOps

* [Ansible](https://github.com/verdaccio/verdaccio/blob/master/wiki/ansible.md)
* [Docker](https://github.com/verdaccio/verdaccio/blob/master/wiki/docker.md)


### Recipes

* [Learn how to protect your packages](https://github.com/verdaccio/verdaccio/blob/master/wiki/recipes/protect-your-dependencies.md)
<br>
<br>


***

# Información extra

* [Web del paquete](http://www.verdaccio.org/)
* [git del paquete con info resumen](https://github.com/verdaccio/verdaccio)
* [Documentación original del paquete](https://github.com/verdaccio/verdaccio/tree/master/wiki)
* [git de Sinopia, el paquete original](https://github.com/rlidwka/sinopia#using-private-packages)
* [Tutorial de configuración de Sinopia](http://resolvethis.com/how-to-setup-a-private-npm-repository-with-sinopia/)
* [Tutorial de configuración de Sinopia II](https://www.robinhermans.net/hosting-a-private-npm-registry-using-sinopia/)
* [alternativa a estudiar I](https://github.com/mbrevoort/node-reggie)
* [alternativa a estudiar II](https://github.com/krakenjs/kappa)