# 3.1 Comandos en Ambiente Ubuntu
En está sección hablaremos sobre los comandos más usados en el sistema operativo Linux (Ubuntu), daremos una breve explicación de su uso y funciones, además de intentar compararlos con algunos de sus similares en el cmd de Windows.

## 3.1.1 Ping
Envía paquetes ECHO_REQUEST a la dirección que se especifique en el comando [13]. Es muy similar al ping de Windows en estos sentidos de funcionalidad y descripción, siendo usado también para ver si tiene comunicación con la red. Pero, a diferencia, el comando sin parámetros hace que los paquetes se entreguen indefinidamente.

## 3.1.2 Tracepath & Traceroute
Estos dos son similares en funcionamiento, pero necesitan requisitos diferentes para su uso, siendo el primero instalado por defecto en Ubuntu, mientras que el segundo se tiene que instalar y dar permisos de root. Este comando traza la ruta de red a un destino que especifique e informa de cada "salto". Se usa para ver en donde se encuentra los problemas de rendimiento en la red [13]. Tiene su parecido al `tracert` de Windows.

## 3.1.3 Mtr
Este comando combina `ping` y `tracepath` es uno solo, este seguirá enviando paquetes indefinidamente, mostrando la latencia e informando de cualquier problema [13].

## 3.1.4 Ifconfig
Este comando tiene una variedad de opciones, configurar, afinar y depurar las interfaces de red del sistema. También es una forma de ver la IP y otra información de interfaz de red [13]. Se parece mucho al `ipconfig` del cmd, no solo en apariencia, sino en funcionamiento para ver la IP y otra información.

## 3.1.5 Ip Adress Show
Comando que es igual al `ifconfig`, pero mucho más amigable y completo [13].

# 3.2 Conclusión de Sección
Podemos concluir que el tema de diagnostico de redes es universal para todos los sistemas operativos, siendo que aunque cambiemos entre ellos podemos ver comandos que tienen los mismos funcionamientos entre si, con mucho parecido en su sintaxis. Podemos deducir con esto que la creación de una red parece ser uno de los objetivos clave que facilitan los sistemas operativos con sus programas de comandos, y a su vez el equipo puede usar los frutos de esa interconexión, aumentando su funcionamiento con nuevas aplicaciones.