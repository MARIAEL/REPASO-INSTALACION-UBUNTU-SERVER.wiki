#INSTALAR APACHE  

sudo apt-get update  
sudo apt-get upgrade  
sudo apt-get install apache2  

#INSTALAR MYSQL  

sudo apt-get install mysql  

**NOTA**.- Es conveniente tener distintas contraseñas para el servidor y para la base de datos.  
Con la base de datos mysql hay que ser muy cuidadoso porque contiene o puede contener información sensible y confidencial.  

#LTS  
LTS son las siglas de Long Term Support, que viene a significar Soporte a Largo Plazo.  
Si una versión de Ubuntu es LTS, esto significa que es una versión de Ubuntu que tendrá soporte y será actualizada durante más tiempo que una versión normal.  
Del mismo modo, las versiones LTS suelen ser versiones más estables y probadas que el resto.  
Estas son las versiones más recomendables para instalar .

#USR  

Los archivos informáticos que terminan con el sufijo USR son archivos de configuración de usuario asociados con las aplicaciones que utilizan una base de datos.  
Estos archivos tienen características específicas para los usuarios individuales, por encima y más allá de las definiciones asignadas por el software informático.  
Los archivos USR son autoría de los programas que utilizan bases de datos para funcionar. Cada vez que a un usuario se le asigna una cuenta para utilizar una aplicación, un archivo de configuración se ha escrito sobre ese individuo específico. Esto puede incluir derechos de acceso específicos, preferencias de usuario y verificación de contraseña.  
Los archivos que terminan en USR no se pueden abrir ni modificar en un editor de texto. Los archivos de configuración se deben cambiar en la aplicación original.  

#GRUP  

GNU GRUB (GNU GRand Unified Bootloader) es un gestor de arranque múltiple, desarrollado por el proyecto GNU que se usa comúnmente para iniciar uno, dos o más sistemas operativos instalados en un mismo equipo.  

Se usa principalmente en sistemas operativos GNU/Linux. 


#PUTTY  

**¿Qué es PuTTY y para qué sirve?**    

PuTTY es un cliente SSH y Telnet con el que podemos conectarnos a servidores remotos iniciando una sesión en ellos que nos permite ejecutar comandos.  
El ejemplo más claro es cuando empleamos PuTTY para ejecutar comandos en un servidor VPS y así poder instalar algún programa o configurar alguna parte del servidor.  
El ejemplo más claro de uso es conectarse a nuestro router domestico para configurarlo a través de Telnet y abrir puertos, etc.  
Resumiendo, con PuTTY conseguimos abrir una sesión de línea de comandos en el servidor remoto para administrarlo.
Descargar PuTTY  
PuTTY se puede descargar directamente desde su página oficial, que no luce un gran diseño pero nos permite descargar PuTTY gratis e incluso otras aplicaciones complementarias.  

**Ventajas de PuTTY**  

Esta aplicación es como todas, tiene sus partes buenas y partes malas, tiene grandes ventajas como las siguientes:  

Es gratuito y de código abierto.  
Disponible para varias plataformas (Windows y Linux).  
Es una aplicación portable.  
Interfaz sencilla y manejable.  
Muy completo y ofrece una gran flexibilidad con multitud de opciones.  
Está en constante desarrollo.  

**Uso básico de PuTTY**

![](http://grabilla.com/05202-e93d3c9b-c1ca-4368-8de2-d319d6c72293.png) 

Tras ejecutar PuTTY se nos muestra el apartado Session con las opciones básicas y tan sólo hay que:  
Introducir la IP o Hostanme del servidor remoto.  
Seleccionar el puerto (normalmente para conectar a través de SSH es el 22 por defecto).  
Seleccionar en connection type la opción SSH (ya suele venir marcada por defecto).  
Hacemos click en el botón Open.  
Puede que se nos muestre alguna advertencia, la cual aceptamos y tras unos segundos nos solicitará nuestro nombre de usuario y contraseña para iniciar sesión en el servidor remoto.  
Con esos pasos tan sencillos ya estaremos conectados con nuestro servidor remoto.  
PuTTY es una herramienta muy potente, con la que podemos hacer cosas como crear un proxy SOCKS con un túnel SSH entre muchas otras.  

Para instalar Putty ejecutar:  

sudo apt-get install openssh-server  


#PHP  

sudo apt-get install php5  

#FILECILLA  - VSFTPD  - FTP  

sudo nano vsftpd.conf  

Un servicio FTP es uno de los soportes básicos de otros servicios que puedas ofrecer en un servidor para posibilitar el acceso a los ficheros presentes en el mismo.  
Una de las soluciones más conocidas en Linux es VSFTPD (Very Secure FTP Daemon, demonio de FTP muy seguro), de hecho es la elegida por distribuciones como Ubuntu para ofrecer ese servicio por defecto.    

Veamos brevemente cómo ponerlo en marcha.  

**Instalación**  

Deberemos instalar el paquete: vsftpd en nuestro equipo.  

Si utilizamos:

Debian, Ubuntu y otras derivadas:  
apt-get install vsftpd  

Red Hat, Cent OS, Fedora y derivadas:  
yum install vsftpd  


**Configuración**

Ahora que tenemos instalado el servicio deberemos asignar usuarios y enjaularlos para que sólo puedan acceder a los espacios que determinemos.  
El fichero de configuración, al igual que todo este tipo de servicios, está en el directorio /etc, es el siguiente:  
/etc/vsftpd.conf.

El fichero es bastante autoexplicativo pero aún así vamos a comentar las líneas de mayor interés:  

Acceso a usuarios anónimos: anonymous_enable  
Mensaje de bienvenida: ftpd_banner  
Permitir escritura en el servidor (lo más frecuente será activarla): write_enable  
Enjaular a los usuarios (necesario para asegurar la confidencialidad de los datos). Tres ficheros:  
chroot_local_user=YES  
chroot_list_enable=YES  
chroot_list_file=/etc/vsftpd/chroot_list  

Con esto terminamos de configurar las opciones básicas.  
Lo que tenemos que hacer ahora es crear el fichero chroot_list que contendrá una lista de los usuarios a enjaular de la siguiente forma:  

usuario1

usuario2

Y así todos. Sólo tendremos que crear tantas líneas con usuarios del sistema que vayan a tener acceso al FTP como queramos.  

Expliquemos este punto. Los usuarios del servicio FTP serán los usuarios del sistema. Se pueden usar los llamados “usuarios fantasmas”, pero en este manual no nos centraremos en este punto. Veamos cómo crear y gestinar los usuarios.  

**Crear usuarios**  

Ya que tenemos el servicio configurado en sus opciones básicas pasemos a crear los usuarios que accederán al sistema. Los usuarios serán por defecto los del sistema pero podemos crear usuarios que no tengan shell asignada para dedicarlos ex professo al uso del FTP.  

Crearemos un usuario y lo asignaremos a /var/www/html que es donde se encuentran los datos web, el usuario se llamará “prueba” y tendrá de contraseña “probando”.

$ sudo adduser –home /var/www/html –no-create-home –shell /bin/bash prueba

Ahora nos pedirá la contraseña y paso seguido debemos añadir el usuario al grupo del FTP:

$ sudo addgroup prueba ftp

Repetiremos los mismos pasos, sin olvidarnos de darlos de alta en el fichero para enjaularlos. Con esto ya tendremos listos los usuarios.

Inicio del servicio

Lo siguiente será iniciar el servicio:

/etc/init.d/vsftpd start

En caso de querer reiniciarlo:

/etc/init.d/vsftpd restart

