# 1.1 Comandos de Red

En está sección se documentara las pruebas hechas de los comandos de red en el cmd de Windows con sus respectivas imágenes, además, de suministrar un análisis de los resultados obtenidos, explicaciones de su uso y por ultimo su funcionamiento.


## 1.1.1 Ipconfig

Muestra todos los valores actuales de la configuración TCP/IP, además, actualiza la configuración del Protocolo de configuración dinámica de host (DHCP) y del Sistema de nombres de dominio (DNS). Se puede usar sin parámetros, en este caso muestra la IPv4, IPv6, mascara de subred y la puerta de enlace predeterminada [5].

![Ipconfigprueba#1](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ipconfigprueba-%231.PNG?raw=true)

La sintaxis de este comando es:

> ipconfig [Parámetro A] [Parámetro B] [Valor B]

La sintaxis con completa con los comandos es [5]:

> ipconfig [/allcompartments] [/all] [/renew [<adapter>]] [/release [<adapter>]] [/renew6[<adapter>]] [/release6 [<adapter>]] [/flushdns] [/displaydns] [/registerdns] [/showclassid <adapter>] [/setclassid <adapter> [<classID>]]

Algunos de los parámetros que usamos en las pruebas fueron [3] [5]:

* `ipconfig -all`: Nos muestra más cosas que con un `ipconfig`, esta información es de hecho la configuración completa de TCP/IP.
* `ipconfig -displaydns`: Muestra el cache de de resolución de cliente DNS. Muestra las paginas frecuentemente abiertas.

![Ipconfigprueba#2](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ipconfigprueba-%232.PNG?raw=true)

_En está imagen se muestra la información completa del TCP/IP._

![Ipconfigprueba#3](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ipconfigprueba-%233.PNG?raw=true)

_En está imagen se muestra la que ocurre al hacer `ipconfig -displaydns`._


## 1.1.2 Ping

Ping (Packet Internet Groper) es un comando que comprueba la interconexión IP a otro equipo TCP/IP mediante mensajes ICMP. Estos mensajes se muestran como respuestas de eco, correspondiendo cada una a un mensaje, junto con el tiempo de vida del mensaje y los tiempos de ida y vuelta. [4] Este comando se usa para hacer verificación de dispositivos interconectados en una red [2], además, también se usa para ver el nombre del equipo y la dirección IP del equipo, si al hacer ping con los dos y el nombre sea incorrecto, es posible que se tenga un problema de resolución de nombres [4].

Hicimos las primeras pruebas del comando utilizando ping en el cmd sin más, el resultado fue que nos enseño los parámetros del comando, junto a una descripción de su funcionamiento.

![Pingprueba#1](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Pingprueba-%231.PNG?raw=true)

Hay varios parámetros para el comando, pero la sintaxis siempre es la misma:

> ping [Parámetro 1] [Valor 1] [Parámetro 2] [Valor 2]

Con todos los comandos disponibles quedaría así la sintaxis [4]:

> ping [/t] [/a] [/n <count>] [/l <size>] [/f] [/I <TTL>] [/v <TOS>] [/r <count>] [/s <count>] [{/j <hostlist> | /k <hostlist>}] [/w <timeout>] [/R] [/S <Srcaddr>] [/4] [/6] <targetname>

Podemos cambiar muchas de las características de los mensajes desde [4]:
* El período de vida agregándole `ping -i [TTL]`. Por default es el determinado para el host. El máximo es 255. Nota: Esta opción es útil para evitar que los mensajes estén indefinidamente.
* Número de mensajes que queremos que se envíen, solo ingresamos `ping -n [Número de mensajes]`. El valor predeterminado es 4.
* Tamaño del mensaje en bytes, con `ping -l [Tamaño]`. El valor predeterminado es 32. Máximo 65.527.

Esos son los que hemos utilizado con mayor frecuencia, hay otros que no cambian algún rasgo del mensaje, sirven para hacer pruebas, como:
* `ping -t`. Hace ping, hasta que interrumpamos o pausemos el proceso. Para detenerlo tendremos que hacer Ctrl+C.

![Pingprueba#2](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Pingprueba-%232.PNG?raw=true)

En estás dos pruebas podemos apreciar como hacemos uso de `ping -n` y de `ping -t`, enviando mensajes a Google y al localhost respectivamente. Más de nuestras pruebas fueron en los parámetros no explicados anteriormente, aunque no hay cambios apreciables usar algunos de ellos, buscando más allá encontramos que cambian ciertas características al ser enviados por IP.

![Pingprueba#3](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Pingprueba-%233.PNG?raw=true)


## 1.1.3 Tracert

Este comando sirve para hacer diagnósticos , su uso es para determinar la ruta de acceso a un destino mediante envío de mensajes de solicitud de eco del protocolo ICMP o mensajes ICMPv6, con períodos de vida que aumentan incrementalmente [7].

Cuando se utiliza sin parámetros, se obtendrá la lista de estos, con una explicación de su funcionamiento.

![tracertprueba#1](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Tracerprueba-%231.PNG?raw=true)

La sintaxis completa del comando es:

> tracert [/d] [/h <maximumhops>] [/j <hostlist>] [/w <timeout>] [/R] [/S <srcaddr>] [/4][/6] <targetname>

Sus parámetros se usan para cambiar ciertas características del mensaje o la dirección de origen, algunas de nuestras pruebas fueron:

* `tracert google.com.co`: Envía los paquetes al host de google, nos muestra el recorrido que hizo hasta llegar al destino, con sus tiempos en milisegundos [7].

![tracertprueba#2](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Tracerprueba-%232.PNG?raw=true)

* `tracert -h 50 google.com.co`: Especifica el número máximo de saltos en la ruta de acceso [7].

![tracertprueba-3#](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Tracerprueba-%233.PNG?raw=true)

* `tracert -w 3000 google.com.co`; Especifica la cantidad de tiempo en milisegundos que se esperará a que se reciba el tiempo ICMP superado o el mensaje de respuesta eco. Si no se recibe en el tiempo, se muestra un "*". El tiempo por default es de 4 segundos [7].

![tracertprueba#3](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Tracertprueba-%234.PNG?raw=true)


## 1.1.4 Netstat

Este comando muestra las conexiones TCP activas, los puertos en los que escucha el equipo, las estadísticas ethernet, la tabla de enrutamiento IP, las estadísticas IPv4 y las estadísticas de IPv6 [6]. Este comando es básico como `ping` e importante, algunos de los elementos que muestran son las estadísticas de tráfico, las conexiones abiertas, y las que se están cerrando o restableciendo. Si muchos de estas conexiones se hacen un crecimiento inusual puede deberse a un grave error o a un ataque externo [1]. Al usarlo sin ningún parámetro se ve esto:

![netstatprueba#1](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Netstatorueba-%231.PNG?raw=true)

Estos son todos los protocolos TCP activos en el equipo [6].

La sintaxis del comando es:

> netstat [-a] [-b] [-e] [-n] [-o] [-p <Protocol>] [-r] [-s] [<interval>]

Algunos de los parámetros que usamos para las pruebas fueron:
* `netstat -e -s`: Nos muestra estadísticas del ethernet, entre estos los bytes y paquetes enviados y recibidos `-e` [3], además, también de todos los protocolos activos cada uno con sus propios elementos `-s` [6].

![netstatprueba#2](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Netstatprueba-%232.PNG?raw=true)}

* `netstat -s -p tcp`: Muestra las conexiones del protocolo especificado, en este caso **TCP**. Organizadas de tal manera que cada uno tenga su espacio [3].

![netstatprueba#3](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Netstatprueba-%233.PNG?raw=true)

* `netstat -o`: Muestra la información de todas las conexiones junto a su IP [6].

![netstatprueba#4](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Netstatprueba-%234.PNG?raw=true)

* `netstat -n [Segundos]`: Muestra el número de conexiones activas, sin embargo, lo expresa de forma numérica [6]. Si ponemos un número como valor de la extensión, al parecer se hará el comando cada número de segundos igual al valor, para detenerlo hay que hacer Ctrl+C.

![netstatprueba#5](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Netstatorueba-%236.PNG?raw=true)

Nota: Por ultimo, falta aclarar que se pueden combinar estos comandos de esta forma [3]:

> `netstat -no` - `netstat -an` - `netstat -ano`

## 1.1.5 PathPing

Pathping nos permite obtener informacion detallada acerca de la latencia de la red y tambien sobre la perdida de paquetes entre la direccion de origen y la direccion destino.

Uso: pathping   [-g lista_host] [-h saltos_máx] [-i dirección] [-n]
                [-p período] [-q núm_consultas] [-w tiempo_espera]
                [-4] [-6] nombre_destino
Opciones:
    -g lista_host    Ruta de origen no estricta en la lista de host.
    -h saltos_máx    Número máximo de saltos para buscar en el destino.
    -i dirección     Utilizar la dirección de origen especificada.
    -n               No resolver direcciones como nombres


## 1.1.6 Telnet

Telnet es un protocolo TCP/IP que permite acceder a equipos remotamente, podremos tambien acceder e iniciar sesión en un ordenador remoto, teniendo acceso a los datos disponibles de ese equipo.

## 1.1.7 Net

El comando de NET es utilizado para casi cualquier aspecto de una red y sus configuraciones, esto incluye la red de impresoras, red de usuarios, etc.
Tener en cuenta que usar "net" solo, te indicara una serie de comandos que puedes utilizar derivados de net, por ejemplo, net computer para agregar o quitar un pc del dominio.
![image](https://user-images.githubusercontent.com/78180258/158308248-7c733b2b-1859-4dd9-b45b-318671866859.png)

## 1.1.8 Route

El comando Route permite El comando ruta le permite realizar entradas manuales en las tablas de enrutamiento de la red. El comando de ruta distingue entre rutas a hosts y rutas a redes al interpretar la dirección de red de la variable Destino, que se puede especificar por nombre simbólico o dirección numérica.

![image](https://user-images.githubusercontent.com/78180258/158308279-e3ca87d2-9504-438f-82c4-42e22f01ab9a.png)

## 1.1.9 Arp
En este protocolo podremos utilizarlo cuando necesitemos hacer cambios o modificaciones en la cache the las direcciones locales, en donde se encuentran las mas recientes direcciones fisicas de algunas ips de las host.
![image](https://user-images.githubusercontent.com/78180258/158308651-78988ec6-3bf0-4eb6-923d-86980d45e601.png)


## 1.1.10 Nbtstat

Es una herramienta de diagnostico de NetBios sobre TCP/IP, esta diseñada para ayudar en la resolucion de problemas de nombres de NetBios.
![image](https://user-images.githubusercontent.com/78180258/158309004-37c70a78-59f8-42eb-a9de-ef539999cbd2.png)

## 1.1.11 netsh

Este comando se utiliza cuando se quiere mostrar o modificar la configuracion de la red de una computadora mientras se esta en uso o corriendo.


## 1.1.12 getmac

Este comando es utilizado para obtener informacion sobre la direccion fisica del adaptador de red o de la tarjeta de interfaz de red que se este utilizando, existen otras maneras de obtenerla como utilizar el comando Ipconfig /all, etc.

![image](https://user-images.githubusercontent.com/78180258/158309359-2b7e0c9e-943f-42e4-b7db-470977924a41.png)

![image](https://user-images.githubusercontent.com/78180258/158309510-af4b49b8-dfaa-4af7-97a5-7ede5b176985.png)

