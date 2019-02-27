* **Goals**:
  * TODO
* **Duration**: 2h
* **Date**: Week 7: Tuesday, March-6th-2019
* This session consist of the teacher's **guidelines** for driving the Lecture, following the learn by doing approach

# Contents

* [Introduction](#introduction)
* [HTTP module web server](#http-module-web-server) 
  * [Exercise 1: Linked servers](#exercise-1-linked-servers)
* [Web Server 1: Using the http.server handler](#web-server-1-using-the-httpserver-handler)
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
* It will launch the **web server**. Go to the browser and open this page: **http://localhost:8000**. This other URLs are equivalent: **http://0.0.0.0:8000/**, http://your-IP:8000**. You should see something like this:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s13-http-module/http-mod-01.png)

The server is showing the **index.html** (that is our main web page). You should be able to **navigate** to the other pages, just **clicking on the links**

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s13-http-module/http-mod-02.gif)

## Exercise 1: linked servers

* Modify the **index.html** file for adding your **name**, your **IP address** and your row number
* **Add two links** in your **main page**: one to the server's of the classmate located at your **right**, and another to the one located on your left, following this scheme:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s13-http-module/src/class-01.svg?sanitize=true)
 
You can use the following template for the **index.html** page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Linked Servers</title>
</head>
<body style="background-color: tomato">
  <h1>Your-name page</h1>
  <h2>IP: 192.168.124.41</h2>
  <h2>Row: 3</h2>
<p>Click on the page you want to access</p>
<a href="green.html">[Green page]</a>
<a href="blue.html">[Blue page]</a>
<a href="pink.html">[Pink page]</a>
  <br><br>
<a href="">[PREV]</a>
<a href="">[NEXT]</a>
</body>
</html>
```

This page looks like this (you can change the background color if you want)

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s13-http-module/http-mod-03.png)

When all the servers are linked, we have created our own small **world wide web**: html documents located in different machines and linked one to each other

# Web Server 1: Using the http.server handler

This is our first version of the web server using the **http.server** module. [Here you can find all the documentation of the http.server module](https://docs.python.org/3/library/http.server.html#module-http.server)


(TODO)

# Servidor 1: Manejador de la biblioteca HTTP

Empezaremos a hacer nuestro **servidor web con código en python**. En esta primera versión, usaremos el propio **manejador que incorpora la biblioteca HTTP**. Será un servidor igual que el que hemos probado en el ejercicio 1, pero escrito en python

[Esta es la documentación del módulo http.server](https://docs.python.org/3/library/http.server.html#module-http.server), para hacer servidores

## Ejercicio 3: server1.py

En este ejercicio pondremos en marcha este código, con la idea de entender qué es lo que hace

* **Estudiar el código**

```python
import http.server
import socketserver

# -- Puerto donde lanzar el servidor
PORT = 8000

# -- Establecer como manejador el propio de la biblioteca http
# -- Es el objeto que se invocará cuando haya peticiones web
Handler = http.server.SimpleHTTPRequestHandler

# Bucle principal. Esperar conexiones web y atenderlas
with socketserver.TCPServer(("", PORT), Handler) as httpd:
    print("serving at port", PORT)

    # Entrar en el bucle principal
    # Las peticiones se atienden desde el manejador
    httpd.serve_forever()
```
* Crear el fichero **server1.py**. Guardarlo en la carpeta **server_web** y lanzarlo:

```bash
python3 server1.py
```

* Abrir el navegador y probarlo. El funcionamiento es el mismo que el del ejercicio 1, pero con nuestro código python

(TODO)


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
