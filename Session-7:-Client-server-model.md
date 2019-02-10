# Session 7. Week 4: Client server model

* **Goals**: 
  * (todo)
* **Duration**: 2h
* **Date**: Week 4: Tuesday, Feb-12th-2019

## Contents

* [Introduction](#introduction)
* (TODO)
* [Authors](#authors)
* [Credits](#credits)
* [License](#license)

## Introduction to computer networks

These are the **guidelines** for the teacher to drive the Lecture. The concepts will be explained during the lecture

* Enter into your linux account. It is **important** that you work during this session in the Lab's computer: we need to execute the python applications inside Lab's local network in other to do the proposed activities
* Do not forget to Update your contents form your github account, in order to have the latest version of your work
* Create a new folder: Session-7 in your PNE repo
* Create a new txt file for taking notes: mynotes.txt
* Introduction to the client-server model: request, response
* Client and servers are applicacions inside a computer (and there are more apps in the same computer)
* Internet. How it works
* **IP address**: Numbers for identifying the network interfaces. IP examples: 216.58.201.174, 8.8.8.8
* **Activity 1**: Find the IP address of your mobile phone. write it down in your mynotes.txt file
* **Exercise 1**: Find the IP address of your mobiel phone at home, or in other place different than the URJC university. Compare the two IPs. ¿Are they the same?
* **Activity 2**: Let's find the IP of your computer in the lab. Open the Terminal and execute this command:

```
ifconfig
```
Along with many other information, you will find your IP Address. Write it down in your notes (we will need it later)

* **Ping!**: Hi there! Are you alive?. Explain the ping command
* **Activity 3**: Let's ping the computer at this IP address: 8.8.8.8

```ping 8.8.8.8```

You **stop** it by pressing **ctr-C**. The ping command also informs you about the time it takes for the Ping message to reach the machine and return to your computer. Notice that the values are not the same. Write down some of them in your notes

* **Activity 4**: Ping your own IP address. And write it down the time
* **Activity 5**: Ask one of your mates for their computer's IP address (in the lab). Ping the machine and write down the time
* **Activity 6**: Ping your mobile phone!. Write down the time
* Domain name: For getting the IP address of a machine we use its domain name
* **Activity 7**: Ping the the www.google.com (URL)

```ping www.google.com```

Notice that it returns also its IP address. Try to ping directly to that IP

* **Activity 8**: Repeat the activity with another domain name (for example github.com, www.urjc.es....)

* **Port concept**: Selecting application inside one machine. App are identified as the (IP, port) pair
* Try Some connections from the browser: to google, urjc.es... change the port


# Introduction to the programming between client and servers

We will learn the **basic ideas*** used for communicating a **client an a server** thought internet

## Local filesystem review

* The communicationg model is very similar to the already know model of reading and writing local files in your computer
* Let's review how to do that writing a python program for reading our mynotes.txt file, and printing the information on the console

```python
# Example for reading a file located in our local filesystem

# -- Filename to read
NAME = "mynotes.txt"

# -- Open the file
myfile = open(NAME, 'r')

# -- myfile is an object!!! Let's see what it has inside

# -- Print the filename
print("Print: file opened: {}".format(myfile.name))

# -- Read the whole file into a string
contents = myfile.read()

# -- Print the files's contents
print("The file contents are: {}".format(contents))
print("The end!")

```

* **Activity 9**: Run the program
* **Activity 10**: Debug the program (step by step execution) Have a look at the objects created
 
## Sockets

* For communicating with a program that is running in another computer we used the socket concept. Instead of opening a local file, it opens a "channel" for communicationg with the other programs. The socket is an object, and as such, it has properties and methods for managing that channel


 




(TODO)
* Reviewing input-ouput with files
* Part I: Introduction to Internet and networks
* IP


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

