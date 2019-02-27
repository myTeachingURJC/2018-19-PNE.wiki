* **Goals**:
  * TODO
* **Duration**: 2h
* **Date**: Week 7: Tuesday, March-6th-2019
* This session consist of the teacher's **guidelines** for driving the Lecture, following the learn by doing approach

# Contents

* [Introduction](#introduction)
* [HTTP module web server](#http-module-web-server) 
* TODO
* [Authors](#authors)
* [Credits](#credits)
* [License](#license)

# Introduction

Python includes an [HTTP module](https://docs.python.org/3/library/http.html) for implementing both HTTP **clients** and **servers** very easily. In the previous week we learn how to implement them from sockets. This week we will learn how to program servers using the HTTP module

We will use a **top-down** approach: starting with the fully-working server provided by the http module. Then we will focused on the internal details for implementing our own servers

# HTTP module web server

The **HTTP module** includes a fully working web server. Let's test it

* **Create a new folder** in your **2018-19-PNE-practices** project. Call it: **session-13**
* **Download** these **html example files** and store them into the **session-13** folder:
  * [index.html](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s13-http-module/examples/index.html)
  * [green.html](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s13-http-module/examples/green.html)
  * [blue.html](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s13-http-module/examples/blue.html)
  * [pink.html](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s13-http-module/examples/pink.html)
* Select the session-13 folder. Right-click on it and chose the **Open in terminal** entry
* From that terminal **execute** the following command:
```
python -m http.server 8000
```
* It will launch the **web server**. Go to the browser and open this page: **localhost:8000**. You should see something like this:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s13-http-module/http-mod-01.png)

The server is showing the **index.html** (that is our main web page). You should be able to **navigate** to the other pages, just **clicking on the links**





(TODO)

La biblioteca HTTP incluye un **ejemplo de servidor web**. Lo lanzaremos y lo configuraremos para servir páginas

## Ejercicio 1: Lanzar servidor y ponerlo en marcha

* Crear un directorio nuevo que se llame **server_web**
* Copiar en él las páginas web que queremos servidor. Aquí hay tres de ejemplo: [green.html](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/Download/green.html), [blue.html](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/Download/blue.html), [pink.html](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/Download/pink.html)
* Lanzar el servidor desde el directorio **server_web**:
```bash
$ python3 -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
```
* Abrir el navegador y conectarse a la URL: **http://0.0.0.0:8000/** Sería equivalente usar **http://localhost:8000** así como nuestra dirección IP y el puerto 8000:  **http://10.1.144.74:8000**

Nos aparecerá un listado con todos los ficheros disponibles en el directorio **server_web**:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/pant-01.png)

Si pinchamos por ejemplo en la página **pink.html**, nos aparecerá esto

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/pant-02.png)

# Exercise 1

(TODO)

# Authors

* [Boni García](https://github.com/bonigarcia)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Credits

* [Alvaro del Castillo](https://github.com/acs). He designed and created the original content of this subject. Thanks a lot :-)

# License

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Links

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
