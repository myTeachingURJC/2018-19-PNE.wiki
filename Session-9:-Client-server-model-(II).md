# Session 9. Week 5: Client-server model (II)
* **Goals**:
  * Learn about the client-server model
  * Write our first server using sockets
  * Understand how the server works
* **Duration**: 2h
* **Date**: Week 5: Tuesday, Feb-19th-2019
* These session consist of the teacher's **guidelines** for driving the Lecture, following the learn by doing approach

## Contents

* [Server side](https://github.com/myTeachingURJC/2018-19-PNE/wiki/Session-9:-Client-server-model-(II)#the-server-side)
* [Example 1: Configuring our first server](#example-1-configuring-our-first-server)
* [Example 2: Waiting for connections](#example-2-waiting-for-connections)
* [Example 3: The echo server](#example-3-the-echo-server)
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

## Example 1: Configuring our first server

This is the code for configuring our server's socket. first the socket should be created. Then bound to the IP and PORT and finally change to **listen mode**

```python
import socket

# Configure the Server's IP and PORT
PORT = 8085
IP = "192.168.1.36"
MAX_OPEN_REQUESTS = 5

# create an INET, STREAMing socket
serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind the socket to the IP and PORT
serversocket.bind((IP, PORT))

# Configure the server sockets
# MAX_OPEN_REQUESTS connect requests before refusing outside connections
serversocket.listen(MAX_OPEN_REQUESTS)

print("Socket ready: {}".format(serversocket))
```
* Run and execute step by step
* Check that non of the configuration methods is blocking the server

## Example 2: Waiting for connections

Once the server is configured, we use the socket's **accept()** method for waiting for a client to communicate. Once the client is connected, a new socket is created (clientsocket). This new socket is **bound** to another port. And it is only use for communicating exclusiverly with that client

```python
import socket

# Configure the Server's IP and PORT
PORT = 8085
IP = "192.168.1.36"
MAX_OPEN_REQUESTS = 5

# create an INET, STREAMing socket
serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind the socket to the IP and PORT
serversocket.bind((IP, PORT))

# Configure the server sockets
# MAX_OPEN_REQUESTS connect requests before refusing outside connections
serversocket.listen(MAX_OPEN_REQUESTS)

print("Socket ready: {}".format(serversocket))

while True:
    # accept connections from outside
    # The server is waiting for connections
    print("Waiting for connections at {}, {} ".format(IP, PORT))
    (clientsocket, address) = serversocket.accept()

    # Connection received. A new socket is returned for communicating with the client
    print("Attending connections from client: {}".format(address))

    # This server do nothing. The new socket is closed
    clientsocket.close()

```

* Run the server. You need to have a client that simply connects to the server. Whenever the clients is connected, a message like this is shown in the console:

```
Attending connections from client: ('192.168.1.36', 51910)
```

* Execute step by step

* This is an example of a client (the same we use the previous week). Just for you to copy&paste:

```python
import socket

# SERVER IP, PORT
IP = "192.168.1.36"
PORT = 8086

# Create the socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# establish the connection to the Server (IP, PORT)
s.connect((IP, PORT))

# Close the socket
s.close()
```


### Example 3: The echo server

Once the server have the new socket for communicating with the client, the use is exactly the same than we did last week with the clients. We use the **send()** and **recv()** socket's method for communicating with the client.

Let's develop a server that just **send back** the request messages from the clients. This is called an echo server (Because it echoed back all the received messsages)

The new socket is passed as an argument to the **processs_client()** function, that is in charge of servicing the client

```python
import socket

# Configure the Server's IP and PORT
PORT = 8086
IP = "192.168.1.36"
MAX_OPEN_REQUESTS = 5


def process_client(cs):
    """Process the client request.
    Parameters:  cs: socket for communicating with the client"""

    # Read client message. Decode it as a string
    msg = cs.recv(2048).decode("utf-8")

    # Print the received message, for debugging
    print("Request message: {}".format(msg))

    # Send the msg back to the client (echo)
    cs.send(str.encode(msg))

    # Close the socket
    cs.close()


# MAIN PROGRAM

# create an INET, STREAMing socket
serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind the socket to the IP and PORT
serversocket.bind((IP, PORT))

# Configure the server sockets
# MAX_OPEN_REQUESTS connect requests before refusing outside connections
serversocket.listen(MAX_OPEN_REQUESTS)

print("Socket ready: {}".format(serversocket))

while True:
    # accept connections from outside
    # The server is waiting for connections
    print("Waiting for connections at {}, {} ".format(IP, PORT))
    (clientsocket, address) = serversocket.accept()

    # Connection received. A new socket is returned for communicating with the client
    print("Attending connections from client: {}".format(address))

    # Service the client
    process_client(clientsocket)
```

This is the test program: a client that just connect to the server, send a message and print the echo from the server

```python
import socket

# SERVER IP, PORT
IP = "192.168.1.36"
PORT = 8086

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# establish the connection to the Server (IP, PORT)
s.connect((IP, PORT))

msg = "Hello"

# Send the request message to the server
s.send(str.encode(msg))

# Receive the servers respoinse
response = s.recv(2048).decode()

# Print the server's response
print("Response: {}".format(response))

s.close()
```

### Multiple requests

TODO
  * Connect 2 clients to the server. The second one is blocked until the server has finish attending the first
  * Show the error: First we prompt the user, and then connect to the server. If we do in reverse order.... You already know what was the effect
  * Termcolor library
  * Show how to configure the interpreter for virtual environment, and adding color libraries....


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