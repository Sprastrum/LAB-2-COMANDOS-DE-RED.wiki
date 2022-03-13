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



## 1.1.4

## 1.1.5

## 1.1.6

## 1.1.7

## 1.1.8

## 1.1.9

## 1.1.10

## 1.1.11

## 1.1.12
