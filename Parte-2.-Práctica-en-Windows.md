# 2.1 Preguntas

En está sección se mostraran las preguntas con sus respectivas figuras, sacadas de la guía de apoyo suministrada:

## 2.1.1 Ejercicio 1

### Problema
Un administrador de red digita el comando de red mostrado en la siguiente figura. ¿Qué significa la dirección de red que se encuentra entre los corchetes?

![Ejercicio!](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ejercicio1.PNG?raw=true)

### Respuesta
La dirección de red que se muestra entre los corchetes es la IP del destino, en este caso Google.com.co, eso se puede deducir. Pero, por una búsqueda rápida de la dirección IP, encontramos que esa dirección le pertenece a Google.com.

![Respuesta1](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Respuesta1.PNG?raw=true)

## 2.1.2 Ejercicio 2

### Problema
Un administrador de red digita el comando de red mostrado en la siguiente figura. ¿Qué quiere decir Tiempo de espera agotado para esta solicitud?

![ejercicio2](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ejercicio2.PNG?raw=true)

### Respuesta
Cuando se obtiene la respuesta "Tiempo de espera agotado para esta solicitud" se refiere a que no obtuvimos respuesta al mensaje que enviamos y se perdió, lo podemos deducir por la cantidad de mensajes que se enviaron y perdieron, siendo un 100% de perdida, esto puede a deberse a muchas razones.

## 2.1.3 Ejercicio 3

### Problema
Un administrador de red digita el comando de red mostrado en la siguiente figura. Explique el significado de: (1) bytes=32, (2)tiempo=7ms, y (3)TTL=64.

![ejercicio3](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ejercicio3.PNG?raw=true)

### Respuesta
El significado de:
* (1) es el tamaño en bytes que tiene el mensaje. Podemos cambiar el tamaño con el parámetro `-l [Tamaño]`, por default es 32, el máximo es  65.527.
* (2) es el tiempo en que el mensaje es enviado al destino hasta que regresa al origen, este valor esta dado en milisegundos.
* (3) es el tiempo de vida del paquete enviado, esto sirve para evitar que este el paquete se envié indefinidamente. Se puede modificar el TTL con el comando `-i [TTL]`.

## 2.1.4 Ejercicio 4

### Problema
Un administrador de red digita el comando de red mostrado en la siguiente figura. ¿Qué direcciones IP y físicas se muestran en la figura? ¿Qué significa direccionamiento dinámico?

![ejercicio4](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ejercicio4.PNG?raw=true)

### Respuesta
* **Direcciones IP:** Interfaz 192.168.1.213 (192.168.1.1-192.168.1.229) son las asignadas a los dispositivos conectados a la red virtual, los últimos dígitos cambian ya que debe determinar la ubicación a donde se deben enviar. Las direcciones físicas : Interfaz 0x2 (00-0c-f1-86-5e-b9 00-80-ad-04-4e-29) esta dirección nunca cambiara, siempre será la misma sin importar donde se encuentre el Host.

* **Direccionamiento Dinámico:** es el que nos ofrece una IP que con el tiempo se va cambiando y esto le da la posibilidad a los ISP de ofrecer mas líneas de internet de las que pueden soportar.

## 2.1.5 Ejercicio 5

### Problema
Un administrador de red digita el comando de red mostrado en la siguiente figura. Explique los términos Destino de red, Máscara de red, Puerta de acceso, Interfaz, Métrica.

![ejercicio5](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ejercicio5.PNG?raw=true)

### Respuesta
* **Destino de Red:** Representa un rango de direcciones Host y algunas veces de rango de direcciones de red y también Host [8].
* **Mascara de red:** Es una combinación de Bits que sirve para ámbito de una red de ordenadores, su función principal es indicar la dirección IP del numero de la red [9].
* **Puerta de Acceso:** Es el dispositivo que actúa de Interfaz entre aparatos y dispositivos el cual logra una conexión entre estos donde permite compartir recursos entre distintos ordenadores [10].
* **Interfaz:** Sirve para nombrar ya sea una conexión funcional entre dos sistemas ya sea programas, dispositivos o componentes de cualquier tipo [11].
* **Métrica:** Es un valor que se asigna a una ruta IP para una interfaz de red en particular que identifica el costo así sea con el uso de esa ruta [12].

## 2.1.6 Ejercicio 6

### Problema
Un administrador de red digita el comando de red mostrado en la siguiente figura. ¿Para qué sirve esa información? ¿Realiza la misma función de `netstat –p TCP`?

![ejercicio6](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ejercicio6.PNG?raw=true)

### Respuesta

La informacion que se muestra por el comando netstat es util cuando se requiere monitoriar las conexiones dentro de la red, haciendo que se pueda resolver un problema si se detecta, ya que tambien permite configurar.

The netstat -p TCP  hace lo mismo pero con la diferencia que solo va a mostrar especificamente a el protocolo de TCP, muestra una lista de las conexiones de la red pero TCP.
![image](https://user-images.githubusercontent.com/78180258/158310351-936efd26-8347-4149-877a-a7de535491f5.png)


## 2.1.7 Ejercicio 7

### Problema
Un administrador de red digita el comando de red mostrado en la siguiente figura. ¿Qué significa Traza? ¿Qué indica el número de saltos? ¿Qué significa el <1 ms en cada salto? ¿Para qué se realiza una Traza?¿En qué momento es útil utilizar el comando `tracert`?

![ejercicio7](https://github.com/Sprastrum/LAB-2-COMANDOS-DE-RED/blob/master/Imagen/Ejercicio7.PNG?raw=true)

### Respuesta

Una traza es una captura de todo el tráfico de red que se envía y se recibe entre dos o más puntos de la red (un teléfono, un ordenador, un router, etc.) de forma que se pueda ver qué se envía y se recibe.

El numero de saltos indica la cantidad de veces que tuvo que moverse entre la nube de redes o dispositivos que estan conectados entre si hata llegar a la direccion deseada o pagina web que se muestra, que en este caso no hay comunicacion.

1 ms significa que el retraso es de 0,001 segundos.

una traza se realiza para ver en que contexto se encuentra el dispositivo que estamos viendo.

El comando tracert es util cuando debemos saber el camino que esta tomando un paquete y cuanto tiempo esta durando, esto ayuda a localizar si hay algun nodo o punto con fallas mientras se quiere llegar a un destino, o si existe un bucle de enrutamiento que no permite llegar.