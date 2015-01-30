#**Instalando y configurando Node.JS**

<p align="center">
<img src="http://l4c.me/fullsize/nodejs-1331208992.png" title="Node.JS" width="400" height="250">
</p>

[Node.JS](http://es.wikipedia.org/wiki/Node.js) es un entorno de programación en la capa del servidor basado en el lenguaje de programación ECMAScript, asíncrono, con I/O de datos en una arquitectura orientada a eventos y basado en el motor V8 de Google.

Tiene un "repositorio" de paquetes o frameworks que puedes utilizar mientras desarrollas. Se encuentran como NodePackageManager(NPM).

Pasamos a la instalación en los diferentes entornos: 
* Linux 
* En la Nube (Cloud 9 Ide)

##**Linux**

Voy a ir sobre los pasos con Ubuntu pero no deberías tener problema con otra distribución.
En linux la forma de tener NodeJS es bajando el source (de la version que mas nos guste), compilarlo, e instalarlo.

Para descargarlo se puede hacer de varias opciones, yendo a la página y descargando el node-v0.X.tar.gz, o podemos usar git haciendo un clone del source. Si quieren elejir y tirar un cURL (o descargar) una version en particular pueden verlo en Distribuciones de Node

Después de tener el tar.gz vamos a hacer los pasos de descomprimir, crear una carpeta, configurar el paquete, compilarlo e instalarlo:

Abrimos el terminal, nos posicionamos donde tenemos el .tar.gz y hacemos lo siguiente:

- See more at: http://fernetjs.com/2011/12/configurando-nodejs/#disqus_thread


##**Windows**

Descargamos el instalador de la página oficial de NodeJS. 
Abrimos la consola (cmd.exe) y probamos la versión de Node.JS instalada:

``` 
> node -v
```

Ahora probaremos algo de javascript:
``` 
> node
> var prueba = "Hola Node.JS"; 
> console.log(prueba);
```

listo!, ya lo tenemos instalado.


, node instalado en windows. Para lo que respecta NPM, ya lo tenemos, vamos a ver la version:

01
npm -v
Eso es todo, ya tenemos node y npm instalado para empezar a codear. Si queremos instalar paquetes del NPM:

01
npm install [paquete]
Se van a instalar con sus dependencias solito.

- See more at: http://fernetjs.com/2011/12/configurando-nodejs/#disqus_thread

 reconoce de forma automática nuestro sistema operativo y en el boton "Install" sirve como enlace para descargar la versión más reciente para tu sistema operativo.

![Instalar node.js](http://i.imgur.com/eqQBl4n.png)

## Windows
Instalar node.js en windows es muy fácil, solo se descarga el archivo .exe o .msi se da doble click sobre el archivo y se siguen los pasos de instalación. (siguiente, siguiente..., finalizar).

Este creará en el menú inicio el acceso a la consola para node.js que basicamente es una ventana de ms-dos donde podremos ejecutar los comandos para correr una aplicación o instalar módulos para nuestras aplicaciones.

El NPM se instala durante la instalación de node.js, asi que no es necesario instalar desde otro archivo de instalación.

## Linux
Descargar el archivo .tar.gz desde [nodejs.org](http://nodejs.org/) es la manera mas complicada, esto por cuestiones de dependencias ya que se compila y requiere de todas las dependencias instaladas en la distribución.

Para Linux la mejor opción es usar manejador de paquetes.
#### Debian, LMDE
    sudo apt-get install python g++ make checkinstall
    mkdir ~/src && cd $_
    wget -N http://nodejs.org/dist/node-latest.tar.gz
    tar xzvf node-latest.tar.gz && cd node-v*
    ./configure
    checkinstall #(remove the "v" in front of the version number in the dialog)
    sudo dpkg -i node_*


#### Ubuntu, Mint
    sudo apt-get update
    sudo apt-get install python-software-properties python g++ make
    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install nodejs


#### openSUSE & SLE
    sudo zypper ar http://download.opensuse.org/repositories/devel:/languages:/nodejs/openSUSE_12.1/ NodeJSBuildService 
    sudo zypper in nodejs nodejs-devel


#### Fedora
    sudo yum install npm


#### RHEL/CentOS/Scientific Linux 6
    su -c 'yum install npm'


#### Arch Linux
    pacman -S nodejs


#### FreeBSD and OpenBSD
    /usr/ports/www/node


## MAC OSX
Usando [homebrew](https://github.com/mxcl/homebrew)

    brew install node

Usando [macports](http://www.macports.org/)

    port install nodejs


###### Enlaces externos:
- [node.js - wikipedia](http://es.wikipedia.org/wiki/Nodejs)
- [http://nodejs.org/](nodejs.org)
- [Installing Node.js via package manager](Installing-Node.js-via-package-manager)