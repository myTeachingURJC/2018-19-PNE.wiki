# Session 9. Week 5: Client-server model (II)
* **Goals**:
  * Learn about the client-server model
  * Write our first server using sockets
  * Understand how the server works
* **Duration**: 2h
* **Date**: Week 5: Tuesday, Feb-19th-2019
* These session consist of the teacher's **guidelines** for driving the Lecture, following the learn by doing approach

## Contents

* (TODO)
* [Authors](#authors)
* [Credits](#credits)
* [License](#license)

## The server side

  * The servers initially create one socket, bound to the IP and the PORT where the clients should connect
  * They wait, until a client connects
  * In our examples: the server only can attend one client at a time
  * Once the client is connected, a **new socket** is created: this sockets allows the server to communicate with the client
  * The server reads the request message, process it and generates the response
  * Then it waits for the next client
  * The clients are queued

## Example 1: configuring our first server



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