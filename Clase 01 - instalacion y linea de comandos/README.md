# Instalación y linea de comandos

## Introducción

Bienvenidos y bienvenidas a esta primera clase de una serie de videos dedicada a la formación en administración de sistemas GNU/Linux.

El objetivo de esta serie es desarrollar progresivamente los conocimientos y las habilidades necesarias para comprender, utilizar y administrar sistemas basados en GNU/Linux, abordando tanto sus fundamentos teóricos como su aplicación práctica.

A lo largo de los encuentros se explorarán las herramientas, los componentes y los mecanismos que permiten gestionar un sistema operativo, trabajando sobre escenarios reales y laboratorios que faciliten la comprensión de su funcionamiento.

La propuesta no consiste simplemente en aprender comandos o seguir procedimientos, sino en comprender qué sucede dentro del sistema, cómo interactúan sus componentes y qué criterios utiliza un administrador para analizar problemas, tomar decisiones y resolverlos.

Cada encuentro abordará un conjunto de conceptos relacionados, construyendo una base de conocimientos que permita avanzar progresivamente hacia tareas de administración cada vez más complejas.

## Distribuciones GNU/Linux

GNU/Linux es un sistema operativo que puede adaptarse a diferentes necesidades y entornos de trabajo. A diferencia de otros sistemas operativos, no existe una única versión de GNU/Linux, sino numerosas distribuciones desarrolladas y mantenidas por comunidades, organizaciones y empresas.

Una **distribución GNU/Linux** es un sistema operativo construido a partir del kernel Linux y un conjunto de herramientas, bibliotecas, aplicaciones y componentes de software que permiten utilizar y administrar el sistema.

Cada distribución establece sus propios criterios respecto de la selección de paquetes, los mecanismos de actualización, la configuración predeterminada y el soporte ofrecido a sus usuarios.

Aunque comparten el kernel Linux y numerosos componentes, las distribuciones pueden diferenciarse considerablemente en su funcionamiento, administración y objetivos.

### Distribuciones de escritorio

Las distribuciones de escritorio están orientadas al uso cotidiano de computadoras personales y estaciones de trabajo. Generalmente incluyen entornos gráficos, aplicaciones de oficina, navegadores web, herramientas multimedia y mecanismos de configuración que facilitan la interacción con el sistema.

Entre las distribuciones más conocidas se encuentran:

- **Ubuntu Desktop:** distribución basada en Debian, desarrollada por Canonical, orientada tanto a usuarios particulares como a entornos profesionales.
- **Linux Mint:** distribución basada principalmente en Ubuntu, reconocida por su entorno de escritorio Cinnamon y su facilidad de uso.
- **Fedora Workstation:** distribución patrocinada por Red Hat, caracterizada por incorporar tecnologías recientes del ecosistema GNU/Linux.
- **Debian:** distribución comunitaria reconocida por su estabilidad y su amplio repositorio de paquetes.
- **openSUSE Tumbleweed:** distribución de actualización continua que incorpora nuevas versiones del software mediante un modelo *rolling release*.
- **Manjaro:** distribución basada en Arch Linux, orientada a facilitar su instalación y utilización en equipos de escritorio.

### Distribuciones de servidores

Las distribuciones orientadas a servidores priorizan la estabilidad, la seguridad, el mantenimiento y la disponibilidad de servicios.

Generalmente permiten realizar instalaciones mínimas, sin entorno gráfico, reduciendo la cantidad de componentes instalados y los recursos necesarios para ejecutar el sistema operativo.

Están diseñadas para ejecutar servicios de red, servidores web, bases de datos, aplicaciones empresariales, sistemas de almacenamiento y plataformas de virtualización, entre otras funciones.

Entre las distribuciones más utilizadas se encuentran:

- **Debian:** ampliamente utilizada en servidores debido a su estabilidad, mantenimiento comunitario y disponibilidad de paquetes.
- **Ubuntu Server:** distribución desarrollada por Canonical, con versiones LTS que ofrecen períodos prolongados de mantenimiento.
- **Red Hat Enterprise Linux (RHEL):** distribución empresarial orientada a infraestructuras que requieren soporte comercial y ciclos de mantenimiento prolongados.
- **Rocky Linux:** distribución comunitaria compatible con el ecosistema de Red Hat Enterprise Linux.
- **AlmaLinux:** distribución empresarial de código abierto, orientada a ofrecer compatibilidad con aplicaciones y entornos de RHEL.
- **SUSE Linux Enterprise Server (SLES):** distribución empresarial utilizada en infraestructuras corporativas y entornos de alta disponibilidad.
- **Fedora Server:** edición de Fedora orientada a servidores, con ciclos de actualización más frecuentes.

La diferencia entre una distribución de escritorio y una de servidor no necesariamente se encuentra en el kernel utilizado, sino en los paquetes incluidos, la configuración predeterminada y los objetivos de cada edición.

Una misma distribución puede utilizarse tanto en una computadora personal como en un servidor.

### Distribuciones para contenedores

La utilización de tecnologías de contenerización, como Docker y Podman, introdujo nuevas necesidades relacionadas con el tamaño de las imágenes, la cantidad de dependencias y la seguridad de los entornos de ejecución.

En este contexto existen distribuciones especialmente adecuadas para construir imágenes de contenedores y sistemas operativos diseñados para actuar como anfitriones de plataformas de contenerización.

Es importante distinguir ambos conceptos.

**Distribuciones utilizadas dentro de contenedores**

Las imágenes de contenedores suelen incluir un conjunto mínimo de herramientas, bibliotecas y archivos necesarios para ejecutar una aplicación.

A diferencia de una instalación convencional de GNU/Linux, un contenedor no necesita incorporar su propio kernel, ya que utiliza el kernel del sistema anfitrión.

Entre las distribuciones utilizadas para construir imágenes de contenedores se encuentran:

- **Alpine Linux:** distribución minimalista, reconocida por su reducido tamaño y utilización de musl libc y BusyBox. Es frecuente en imágenes de contenedores.
- **Debian Slim:** variante reducida de las imágenes de Debian, que conserva el ecosistema de paquetes APT.
- **Ubuntu:** utilizada como base de imágenes cuando las aplicaciones requieren bibliotecas, herramientas o dependencias de su ecosistema.
- **Fedora:** proporciona imágenes base que permiten ejecutar aplicaciones utilizando componentes y herramientas propios de Fedora.

**Sistemas operativos anfitriones para contenedores**

También existen sistemas operativos diseñados específicamente para ejecutar y administrar contenedores.

Estos sistemas suelen incorporar mecanismos de actualización automática, configuraciones mínimas y características orientadas a reducir la superficie de ataque.

Entre ellos se encuentran:

- **Fedora CoreOS:** sistema operativo minimalista orientado a ejecutar cargas de trabajo contenerizadas, con actualizaciones automáticas y configuración declarativa.
- **Flatcar Container Linux:** distribución diseñada para ejecutar contenedores en infraestructuras distribuidas, con un sistema de actualizaciones automatizadas.
- **Talos Linux:** sistema operativo minimalista orientado a Kubernetes, administrado mediante una API y diseñado sin una shell convencional para su administración.

La principal diferencia respecto de las distribuciones tradicionales es que estos sistemas están orientados a ejecutar aplicaciones contenerizadas y a reducir las tareas de mantenimiento directo del sistema operativo.

En todos los casos, los contenedores Linux comparten el kernel del anfitrión, aunque puedan utilizar espacios de usuario provenientes de diferentes distribuciones.

## Instalación

Para comenzar a trabajar con GNU/Linux es necesario disponer de un entorno donde ejecutar el sistema operativo.

Existen diferentes alternativas para hacerlo, desde una instalación convencional sobre una computadora física hasta el despliegue de máquinas virtuales en la nube o la ejecución de contenedores.

En esta serie se utilizará **Debian** como distribución de referencia para desarrollar los laboratorios y las prácticas de administración de sistemas.

### A partir de una imagen de disco

Una de las formas tradicionales de instalar GNU/Linux consiste en utilizar una imagen de instalación, generalmente distribuida como un archivo con extensión `.iso`.

Una imagen ISO contiene los archivos necesarios para iniciar un entorno de instalación del sistema operativo. Puede grabarse en un dispositivo USB o utilizarse directamente desde un programa de virtualización.

El procedimiento de instalación permite configurar diferentes aspectos del sistema, como el idioma, la distribución del teclado, el almacenamiento, las particiones, los usuarios y los paquetes de software.

El proceso generalmente comprende las siguientes etapas:

1. Descargar la imagen ISO de la distribución seleccionada.
2. Preparar un dispositivo USB de arranque o crear una máquina virtual.
3. Iniciar el equipo desde la imagen de instalación.
4. Configurar el almacenamiento y las particiones.
5. Crear los usuarios y establecer las credenciales de acceso.
6. Seleccionar los componentes y paquetes que se instalarán.
7. Completar la instalación y reiniciar el sistema.

Una instalación de este tipo proporciona un sistema operativo completo, con su propio kernel Linux, sistema de archivos, servicios y herramientas de administración.

**Debian:** https://www.debian.org/distrib/

### En la nube

Los proveedores de infraestructura en la nube permiten desplegar sistemas GNU/Linux sin realizar manualmente el proceso tradicional de instalación.

En lugar de iniciar un instalador desde una imagen ISO, generalmente se selecciona una **imagen de sistema operativo previamente preparada** por el proveedor.

A partir de esa imagen, la plataforma crea y configura una instancia de máquina virtual con los recursos solicitados, como procesadores virtuales, memoria RAM, almacenamiento y conectividad de red.

El procedimiento habitual consiste en:

1. Seleccionar una imagen de Debian.
2. Definir los recursos de la máquina virtual.
3. Configurar el almacenamiento y las opciones de red.
4. Establecer los mecanismos de autenticación, generalmente mediante claves SSH.
5. Desplegar la instancia.
6. Establecer una conexión remota para comenzar a administrar el sistema.

Una vez desplegada la instancia, se obtiene un sistema GNU/Linux funcional que puede administrarse remotamente.

Entre los proveedores que ofrecen este tipo de infraestructura se encuentran Amazon Web Services (AWS), Google Cloud, Microsoft Azure y DigitalOcean.

### Como contenedor

Otra alternativa consiste en ejecutar un entorno GNU/Linux mediante tecnologías de contenerización como Docker.

A diferencia de una máquina virtual, un contenedor no ejecuta un kernel propio. Los procesos del contenedor utilizan el kernel Linux del sistema anfitrión, mientras que su sistema de archivos y su entorno de ejecución se construyen a partir de una imagen.

Esto permite disponer de un entorno Debian sin realizar una instalación convencional del sistema operativo.

Los contenedores son especialmente útiles para desarrollar laboratorios, ejecutar aplicaciones y experimentar con herramientas sin modificar directamente el sistema anfitrión.

Sin embargo, un contenedor no constituye una instalación completa de GNU/Linux y puede presentar diferencias respecto de una máquina física o virtual, particularmente en la administración de servicios, dispositivos y componentes del sistema.



## Primeros pasos

### Autenticación

Una vez instalado o desplegado el sistema operativo, es necesario autenticarse para acceder a él. El procedimiento depende del entorno en el que se esté ejecutando GNU/Linux.

**Máquina virtual local**

Cuando GNU/Linux se encuentra instalado en una máquina virtual local, el acceso se realiza normalmente desde la pantalla de inicio de sesión (*login*).

El sistema solicita el nombre de usuario y la contraseña establecidos durante el proceso de instalación.

En una instalación sin entorno gráfico, se presenta una terminal de autenticación similar a la siguiente:

```
Debian GNU/Linux 13 debian tty1

debian login:
```

Se introduce el nombre de usuario y se presiona Enter.

```
debian login: sergio
Password:
```

A continuación, se introduce la contraseña. Por seguridad, los caracteres no se muestran en pantalla.

Una vez validadas las credenciales, se inicia una sesión que permite interactuar con el sistema operativo.

```
Linux debian 6.12.0-amd64 x86_64

sergio@debian:~$
```

**Máquina virtual en la nube**

En los entornos cloud, los proveedores suelen ofrecer una consola web que permite acceder a la instancia desde el navegador.

El mecanismo de autenticación depende de la imagen utilizada y de la configuración establecida por el proveedor. Algunas imágenes permiten acceder mediante usuarios y credenciales predefinidos, mientras que otras utilizan claves SSH, contraseñas configuradas durante el despliegue o mecanismos de autenticación administrados por la plataforma.

En estos entornos, el acceso inicial puede realizarse desde la consola web proporcionada por el proveedor, sin necesidad de disponer previamente de un cliente SSH configurado en el equipo local.

Cuando la consola proporciona acceso a una terminal de login, el procedimiento de autenticación es equivalente al de una instalación local.

La disponibilidad de una terminal web y los requisitos de autenticación dependen del proveedor y del tipo de instancia desplegada.

**Finalización de la sesión**

Para finalizar una sesión iniciada desde una terminal de login, se utiliza el comando:

```
sergio@debian:~$ exit
logout
```

El comando `exit` finaliza la shell y, cuando corresponde, cierra la sesión del usuario. En una terminal de login local, el sistema vuelve a solicitar las credenciales de acceso.

Separar el acceso local del acceso cloudSimplificar la explicación de la consola cloud

### Autenticación SSH

En la administración de sistemas GNU/Linux es habitual trabajar con servidores remotos, independientemente de que se encuentren alojados en la nube, en un centro de datos o en las instalaciones de una empresa.

En estos entornos, el acceso al sistema operativo generalmente se realiza mediante **SSH (Secure Shell)**, un protocolo de red que permite establecer conexiones remotas seguras entre dos equipos.

SSH utiliza una arquitectura cliente-servidor. El servidor ejecuta un servicio que escucha las solicitudes de conexión, convencionalmente a través del puerto TCP 22, mientras que el cliente utiliza una aplicación para establecer la comunicación.

A diferencia de protocolos antiguos como Telnet, SSH proporciona mecanismos de cifrado, autenticación e integridad que permiten proteger la información intercambiada durante la sesión.

Una vez autenticado, el usuario puede acceder a una shell del servidor remoto y ejecutar comandos de manera similar a como lo haría desde una terminal local.

#### Establecimiento de una conexión SSH

Para establecer una conexión es necesario conocer la dirección IP o el nombre de dominio del servidor y disponer de las credenciales de acceso correspondientes.

Desde una terminal se utiliza el comando `ssh`, indicando el nombre del usuario y la dirección del servidor, la dirección ip nos la da el proveedor en cas oqeu sea en la nube y en un sistema local usamos el comando `hostaname -I`.

```
ssh usuario@192.168.1.100
```

También puede utilizarse un nombre de dominio:

```
ssh usuario@servidor.ejemplo.com
```

En ambos casos, el cliente intenta establecer una conexión con el servicio SSH del servidor remoto.

Durante la primera conexión, el cliente normalmente solicita confirmar la identidad del servidor mediante la huella digital de su clave pública. Esta huella debe verificarse antes de aceptarla.

Posteriormente, el sistema realiza el procedimiento de autenticación configurado, que puede utilizar una contraseña o claves criptográficas.

Si la autenticación es exitosa, se inicia una sesión interactiva en el servidor remoto.

El comando `ssh` puede ejecutarse tanto desde **PowerShell** como desde el **Símbolo del sistema (CMD)** de Windows.

El siguiente ejemplo muestra una conexión desde Windows hacia un servidor Debian, utilizando el usuario `sergio` y la dirección IP `192.168.1.100`.

**1. Establecimiento de la conexión**

Desde la terminal de Windows se ejecuta:

```
C:\Users\Usuario>ssh sergio@192.168.1.100
```

**2. Verificación de la identidad del servidor**

Durante la primera conexión, SSH muestra la huella digital de la clave pública del servidor y solicita confirmar su identidad.

```
The authenticity of host '192.168.1.100 (192.168.1.100)' can't be established.
ED25519 key fingerprint is SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Una vez verificada la huella digital, se escribe `yes` y se presiona Enter.

```
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.1.100' (ED25519) to the list of known hosts.
```

**3. Autenticación del usuario**

Si el servidor permite autenticación mediante contraseña, SSH solicita la correspondiente al usuario remoto.

```
sergio@192.168.1.100's password:
```

Se introduce la contraseña y se presiona Enter. Por seguridad, los caracteres introducidos no se muestran en pantalla.

**4. Acceso al servidor remoto**

Una vez autenticado, se inicia una sesión interactiva en Debian.

```
Linux debian 6.1.0-amd64 x86_64
sergio@debian:~$
```

El **prompt de la shell** indica que se está trabajando con el usuario `sergio` en el equipo `debian`, dentro de su directorio personal (`~`).

A partir de ese momento, los comandos introducidos se ejecutan en el servidor remoto y no en la computadora Windows desde la que se estableció la conexión.

#### Finalización de la sesión

Una vez finalizadas las tareas de administración, la sesión remota puede cerrarse mediante el comando:

```
exit
```

Este comando finaliza la shell remota y, cuando corresponde, cierra la conexión SSH, devolviendo el control a la terminal del equipo local.



### La shell bash

## La Shell

La **shell** es un programa que permite al usuario interactuar con el sistema operativo mediante la introducción de comandos. Su función principal es interpretar las instrucciones recibidas y ejecutar las operaciones correspondientes.

Cuando un usuario escribe un comando en una terminal, la shell analiza su contenido, identifica la operación solicitada y, según corresponda, ejecuta un programa, una instrucción interna o una combinación de operaciones.

La shell también proporciona herramientas para automatizar tareas, administrar procesos, manipular archivos y controlar la entrada y salida de los programas.

En GNU/Linux existen diferentes intérpretes de comandos, entre los que se encuentran:

- **Bash (Bourne Again Shell):** uno de los intérpretes más utilizados en sistemas GNU/Linux.
- **Zsh (Z Shell):** ofrece funcionalidades avanzadas de interacción, autocompletado y personalización.
- **Fish (Friendly Interactive Shell):** orientado a facilitar el uso interactivo mediante sugerencias y autocompletado.
- **Dash (Debian Almquist Shell):** intérprete ligero, utilizado habitualmente para ejecutar scripts del sistema en Debian.

En esta serie se utilizará **Bash** como intérprete de comandos.

### La terminal y la shell

Aunque habitualmente se utilizan como sinónimos, la terminal y la shell son componentes diferentes.

La **terminal** proporciona la interfaz mediante la cual el usuario introduce caracteres y visualiza los resultados. Puede tratarse de una consola de texto, un emulador de terminal dentro de un entorno gráfico o una sesión remota establecida mediante SSH.

La **shell** es el programa que recibe e interpreta las instrucciones introducidas desde esa terminal.

Por ejemplo, cuando se establece una conexión SSH con un servidor Debian, el usuario puede acceder a una sesión de Bash y ejecutar comandos sobre el sistema remoto.

### El prompt

El **prompt** es el indicador que presenta la shell cuando se encuentra preparada para recibir una nueva instrucción.

En Bash, su apariencia puede personalizarse, aunque en una instalación convencional de Debian suele presentar una estructura similar a la siguiente:

```
sergio@debian:~$
```

Este indicador contiene información sobre la sesión actual:

- `sergio` identifica al usuario que está ejecutando la shell.
- `debian` identifica el nombre del equipo.
- `~` representa el directorio personal del usuario.
- `$` indica, por convención, que la shell se está ejecutando como un usuario sin privilegios de administrador.

El prompt cambia según la configuración de la shell y el directorio en el que se encuentre el usuario.

Por ejemplo:

```
sergio@debian:/etc$
```

En este caso, el usuario se encuentra trabajando dentro del directorio `/etc`.

### Usuarios y niveles de privilegios

GNU/Linux es un sistema operativo multiusuario que permite establecer diferentes niveles de acceso a los recursos del sistema.

Los usuarios convencionales disponen de permisos limitados, mientras que el usuario **root** posee privilegios administrativos que le permiten realizar operaciones sobre prácticamente todos los componentes del sistema.

En las configuraciones habituales de Bash, esta diferencia se refleja mediante el último carácter del prompt.

**Usuario convencional**

```
sergio@debian:~$
```

El símbolo `$` indica convencionalmente que se está trabajando con una shell de usuario sin privilegios administrativos.

**Usuario root**

```
root@debian:~#
```

El símbolo `#` indica convencionalmente que la shell se está ejecutando con privilegios de superusuario.

Esta distinción es importante porque algunas operaciones, como modificar archivos de configuración del sistema, administrar servicios o instalar paquetes, requieren permisos administrativos.

El prompt es solamente una representación visual de la sesión. Los privilegios efectivos dependen de la identidad y los permisos del proceso, no del símbolo que aparece en pantalla.

### Ejecución de comandos

Cuando la shell presenta el prompt, el usuario puede introducir una instrucción y ejecutarla presionando Enter.

Por ejemplo:

```
sergio@debian:~$ whoami
sergio
sergio@debian:~$
```

En este ejemplo, `whoami` muestra el nombre del usuario efectivo que ejecuta el comando.

La shell espera a que finalice la ejecución del programa y, cuando corresponde, presenta nuevamente el prompt, indicando que está preparada para recibir otra instrucción.

## Primeros comandos de GNU/Linux

Una vez iniciada una sesión en la shell, podemos comenzar a interactuar con el sistema operativo mediante comandos.

En esta primera aproximación utilizaremos algunas herramientas básicas para administrar paquetes, consultar información, explorar el sistema de archivos y comprobar la conectividad de red.

### Administración de paquetes con APT

Debian utiliza **APT (Advanced Package Tool)** como herramienta de gestión de paquetes. Esta herramienta permite instalar, actualizar y eliminar programas, así como gestionar las dependencias necesarias para su funcionamiento.

APT obtiene los paquetes desde repositorios de software configurados en el sistema.

La instalación de programas requiere privilegios administrativos.

**Acceder como root**

En una instalación de Debian donde se haya configurado una contraseña para el usuario `root`, podemos acceder a una shell de administrador mediante el comando `su -`.

```
sergio@debian:~$ su -
Contraseña:
root@debian:~#
```

El comando solicita la contraseña del usuario `root`. Una vez autenticado, el prompt cambia de `$` a `#`, indicando convencionalmente que estamos trabajando con privilegios administrativos.

En instalaciones donde la cuenta root esté deshabilitada y se haya configurado `sudo`, el procedimiento de administración será diferente.

En un contenedor Debian iniciado con Docker mediante el procedimiento anterior, normalmente ya estaremos trabajando como `root`, por lo que no será necesario ejecutar `su -`.

**Actualizar la información de los repositorios**

```
apt update
```

Este comando descarga información actualizada sobre los paquetes disponibles en los repositorios configurados. No actualiza los programas instalados.

**Actualizar los paquetes instalados**

```
apt upgrade
```

Este comando instala las actualizaciones disponibles que pueden aplicarse sin eliminar paquetes existentes.

**Instalar programas**

Para instalar un programa utilizamos `apt install`, seguido del nombre del paquete.

Por ejemplo, instalaremos algunas herramientas que utilizaremos durante el laboratorio:

```
apt install iputils-ping procps hostname iproute2
```

Estos paquetes proporcionan herramientas para comprobar la conectividad, consultar procesos, identificar el equipo y obtener información de las interfaces de red. APT instalará únicamente los paquetes que no estén presentes.

**Buscar paquetes**

```
apt search nombre
```

**Consultar información de un paquete**

```
apt show iputils-ping
```

**Eliminar un paquete**

```
apt remove nombre
```

Una vez finalizadas las tareas administrativas, podemos regresar a la sesión del usuario anterior:

```
root@debian:~# exit
logout
sergio@debian:~$
```

Los siguientes ejemplos pueden ejecutarse con un usuario convencional, salvo que se indique lo contrario.

### Identificar el usuario

El comando `whoami` permite conocer el nombre del usuario efectivo con el que se ejecutan los comandos.

```
whoami
```

Ejemplo de salida:

```
sergio
```

### Consultar la fecha y hora

El comando `date` muestra la fecha y hora configuradas en el sistema.

```
date
```

Ejemplo de salida:

```
Mon Dec 14 18:30:00 -03 2026
```

### Identificar el directorio actual

La shell mantiene un directorio de trabajo, que determina desde qué ubicación se interpretan las rutas relativas.

Para conocer su ubicación utilizamos `pwd` (*Print Working Directory*).

```
pwd
```

Ejemplo de salida:

```
/home/sergio
```

### Listar archivos y directorios

El comando `ls` permite visualizar el contenido de un directorio.

```
ls
```

Para obtener un listado detallado:

```
ls -l
```

Para incluir archivos ocultos:

```
ls -la
```

También podemos consultar otros directorios indicando su ruta:

```
ls /
```

Este comando muestra los directorios principales del sistema de archivos GNU/Linux.

Algunos de los más importantes son:

- `/home`: directorios personales de los usuarios.
- `/etc`: archivos de configuración del sistema.
- `/var`: datos variables, como registros y archivos de servicios.
- `/usr`: programas, bibliotecas y recursos compartidos.
- `/tmp`: archivos temporales.
- `/dev`: archivos que representan dispositivos.
- `/proc`: interfaz virtual que proporciona información sobre procesos y el kernel.

Podemos explorar algunos de estos directorios sin modificar su contenido:

```
ls /etc
ls /home
ls /var/log
```

### Cambiar de directorio

El comando `cd` (*Change Directory*) permite cambiar el directorio de trabajo de la shell.

Para desplazarnos al directorio `/etc`:

```
cd /etc
```

Podemos comprobar nuestra ubicación:

```
pwd
```

Salida:

```
/etc
```

Para regresar al directorio personal:

```
cd ~
```

### Identificar el equipo

Cada sistema GNU/Linux dispone de un nombre de equipo, denominado *hostname*.

Para consultarlo:

```
hostname
```

Ejemplo de salida:

```
debian
```

En sistemas que utilizan systemd, el comando `hostnamectl` permite consultar información adicional sobre el equipo y su sistema operativo.

```
hostnamectl
```

Entre los datos que puede mostrar se encuentran el nombre del equipo, la distribución, la arquitectura y la versión del kernel.

En contenedores Debian que no ejecutan systemd como sistema de inicio, `hostnamectl` normalmente no estará disponible para realizar estas consultas.

### Consultar información del sistema operativo

El archivo `/etc/os-release` contiene información que identifica la distribución GNU/Linux instalada.

Podemos visualizar su contenido utilizando `cat`:

```
cat /etc/os-release
```

Este comando muestra información como el nombre de la distribución, su versión y su identificador.

Para consultar la versión del kernel Linux:

```
uname -r
```

Para obtener información adicional del kernel y la arquitectura:

```
uname -a
```

### Consultar el tiempo de actividad

El comando `uptime` permite conocer cuánto tiempo lleva funcionando el sistema desde su último arranque.

```
uptime
```

También muestra la cantidad de usuarios conectados y los promedios de carga del sistema.

En un contenedor Docker, el tiempo de actividad informado normalmente corresponde al kernel del sistema anfitrión, no al tiempo transcurrido desde que se inició el contenedor.

### Consultar información de red

GNU/Linux proporciona herramientas para consultar las interfaces de red, las direcciones IP y las rutas utilizadas para establecer comunicaciones con otros equipos.

**Consultar las direcciones IP**

El comando `hostname`, utilizando el parámetro `-I`, permite mostrar las direcciones IP configuradas en el equipo.

```
hostname -I
```

Ejemplo de salida:

```
192.168.1.100
```

También podemos utilizar el comando `ip`, que proporciona información más detallada sobre la configuración de red.

```
ip addr
```

Este comando muestra las interfaces de red, sus direcciones IPv4 e IPv6 y otra información relacionada con su configuración.

Para obtener una salida resumida:

```
ip -br addr
```

Ejemplo de salida:

```
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.1.100/24
```

En este ejemplo, `lo` corresponde a la interfaz de loopback, utilizada para las comunicaciones internas del equipo, mientras que `eth0` es una interfaz de red que tiene asignada la dirección IPv4 `192.168.1.100`.

**Consultar las interfaces de red**

Para listar las interfaces y sus estados:

```
ip link
```

Este comando permite identificar las interfaces disponibles, sus nombres, direcciones MAC y estados operativos.

**Consultar las rutas de red**

El comando `ip route` permite consultar la tabla de enrutamiento IPv4 del sistema.

```
ip route
```

Ejemplo de salida:

```
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
```

La primera línea indica que el sistema utiliza la dirección `192.168.1.1` como puerta de enlace predeterminada para alcanzar redes que no disponen de una ruta más específica.

La segunda línea identifica la red local `192.168.1.0/24`, accesible directamente mediante la interfaz `eth0`.

### Comprobar la conectividad de red

El comando `ping` permite enviar solicitudes ICMP Echo Request a otro equipo y comprobar si responde.

Por ejemplo, podemos consultar la conectividad con la dirección IP pública de Cloudflare:

```
ping -c 4 1.1.1.1
```

El parámetro `-c 4` limita la prueba a cuatro solicitudes.

Si el equipo remoto responde, podremos observar información sobre los paquetes recibidos y los tiempos de respuesta.

También podemos utilizar un nombre de dominio:

```
ping -c 4 debian.org
```

En este caso, además de comprobar la conectividad, el sistema debe resolver el nombre de dominio para obtener una dirección IP.

La ausencia de respuestas no implica necesariamente que el equipo remoto esté desconectado, ya que algunos sistemas o redes bloquean este tipo de tráfico.

### Administración de privilegios con sudo

El comando `sudo` (*Superuser Do*) permite ejecutar comandos con los privilegios de otro usuario, generalmente `root`, sin necesidad de iniciar una sesión completa como administrador.

En Debian, cuando se establece una contraseña para `root` durante la instalación, el paquete `sudo` puede no estar instalado y los usuarios convencionales no reciben automáticamente permisos administrativos.

#### Instalar sudo

Primero accedemos como `root` utilizando el comando `su -`:

```
sergio@debian:~$ su -
Contraseña:
root@debian:~#
```

Actualizamos la información de los repositorios e instalamos el paquete:

```
apt update
apt install sudo
```

#### Agregar un usuario al grupo sudo

En Debian, los integrantes del grupo `sudo` pueden ejecutar comandos con privilegios administrativos, según la configuración predeterminada del paquete.

Para agregar el usuario `sergio` al grupo:

```
usermod -aG sudo sergio
```

El parámetro `-aG` permite agregar el usuario al grupo indicado sin eliminar su pertenencia a otros grupos.

Podemos verificar la modificación:

```
groups sergio
```

Ejemplo de salida:

```
sergio : sergio sudo
```

#### Iniciar una nueva sesión

Los cambios en la pertenencia a grupos se aplican al iniciar una nueva sesión.

Por lo tanto, finalizamos la sesión de `root` y cerramos la sesión del usuario convencional:

```
root@debian:~# exit
logout
sergio@debian:~$ exit
logout
```

Volvemos a autenticarnos como `sergio` y comprobamos los grupos asociados a la sesión:

```
sergio@debian:~$ groups
sergio sudo
```

#### Probar sudo

Para comprobar su funcionamiento ejecutamos:

```
sudo whoami
```

La primera vez, `sudo` puede solicitar la contraseña del usuario:

```
sergio@debian:~$ sudo whoami
[sudo] password for sergio:
root
```

El resultado `root` confirma que el comando se ejecutó con los privilegios del superusuario.

Podemos realizar otra prueba actualizando la información de los repositorios:

```
sudo apt update
```

De esta manera, el usuario convencional puede realizar tareas administrativas sin mantener una sesión permanente como `root`.

### Debian como contenedor

#### Instalación de Docker

En un sistema Debian que disponga de Docker en sus repositorios, se puede instalar el motor mediante APT:

```
sudo apt update
sudo apt install docker.io
```

#### Crear y ejecutar un contenedor Debian

La imagen oficial de Debian se encuentra disponible en Docker Hub. Se crea un contenedor llamado `debian-lab` y se inicia una sesión interactiva de Bash:

```
sudo docker run -it --name debian-lab debian:stable bash
```

El parámetro `-it` permite interactuar con la terminal del contenedor, mientras que `--name` establece un nombre para identificarlo.

Una vez ejecutado el comando, se obtiene una shell Bash dentro del entorno Debian.

Para comprobar la distribución utilizada:

```
cat /etc/os-release
```

Para salir de la sesión:

```
exit
```

Al finalizar el proceso principal, el contenedor se detiene, pero permanece disponible para volver a utilizarse.

#### Volver a utilizar el contenedor

Para iniciar nuevamente el contenedor y acceder a su terminal:

```
sudo docker start -ai debian-lab
```

De esta manera, se puede continuar trabajando con el mismo entorno Debian, conservando los cambios realizados en su sistema de archivos mientras no se elimine el contenedor.