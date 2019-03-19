* **Goals**:
  * Learning about JSON
  * Learning about API REST
  * Testing our first python program capable of getting remote objects
* **Duration**: 2h
* **Date**: Week 8: Tuesday, March-19th-2019
* This session consist of the teacher's **guidelines** for driving the Lecture, following the learn by doing approach

# Contents

* [Introduction](#introduction)
* [JSON format](#json-format)
  * [Example 1: Reading the person's info from python](#example-1-reading-the-persons-info-from-python)
  * [Example 2: Arrays](#example-2-arrays)
  * [Example 3: Array of objects](#example-3-array-of-objects)
  * [Exercise 1](#exercise-1)
* [API Rest](#api-rest)
  * [Example 4: JSON server](#example-4--json-server)
  * [HTTP.client python library](#httpclient-python-library)
  * [Reading the json object from the client](#reading-the-json-object-from-the-client)
  * [Exercise 2](#exercise-2)
* [Authors](#authors)
* [Credits](#credits)
* [License](#license)

# Introduction

We are about to finish our main goal: being capable of building **python programs** for connecting to **remote computers** and getting information from them. We still need to know an important tool: the **JSON format**. We also need to know how to create clients capable of **reading remote JSON objects** 

# JSON Format

The [JSON](https://en.wikipedia.org/wiki/JSON) format is a **standard** for managing **data** very easily. It allow us to define the **structure of our data**

Imagine that we need to **store information** about **people** in our application: Firstname, lastname and age. Initially we only have one person. We create an **object** in JSON, with the information of this person:

```json
{
    "Firstname": "Troll",
    "Lastname": "Face",
    "age": 20
}
```

We use the **curly brackets {}** to indicate that it is an **object**. Let's save this information in the **person.json** file, and open it with the **browser**. All the **fields** will be displayed in different colors

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/json-01.png)

## Example 1: Reading the person's info from python

Let's learn how to read that information from our python programs. We will use the **json python library**

Our program will open the **person.json** file and create the **person** variable with all the data. Then the information is **printed** on the **console**

```python
import json
import termcolor

# -- Open the json file
f = open("person.json", 'r')

# Read the data from the file
# Now person is a dictionary with all the information
person = json.load(f)

# Print the information of the object
print()
termcolor.cprint("Name: ", 'green', end="")
print(person['Firstname'], person['Lastname'])
termcolor.cprint("Age: ", 'green', end="")
print(person['age'])
```

**Execute** the program. You should see this information on the console:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/json-02.png)

Congrats! You've read your first **JSON file** from python!

## Example 2: Arrays

The JSON format let us define **arrays** of elements, stored in order. The first element is 0, the second 1, and so on. The arrays are created using the **brackets []**

Let's change the **person.json** file for adding a new attribute called **phoneNumber** that is an **array** of the phone numbers of that person:

```json
{
    "Firstname": "Troll",
    "Lastname": "Face",
    "age": 20,
    "phoneNumber": ["1111", "2222"]
}
```
The phone number 0 is "1111" and the phone number 1 is "2222". Let's change our program for printing the new information. The variable **phoneNumbers** contains the **list of phone numbers**. Using a **for loop** we read all the phone numbers and print them on the console

```python
import json
import termcolor

# -- Open the json file
f = open("person.json", 'r')

# Read the data from the file
# Now person is a dictionary with all the information
person = json.load(f)

# Print the information in the object
print()
termcolor.cprint("Name: ", 'green', end="")
print(person['Firstname'], person['Lastname'])

termcolor.cprint("Age: ", 'green', end="")
print(person['age'])

# Get the phoneNumber list
phoneNumbers = person['phoneNumber']

# Print the number of elements int the list
termcolor.cprint("Phone numbers: ", 'green', end='')
print(len(phoneNumbers))

# Print all the numbers
for i, num in enumerate(phoneNumbers):
    termcolor.cprint("  Phone {}:".format(i), 'blue', end='')
    print(num)

```
**Run** the program. This is what is shown in the console

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/json-03.png)

### Example 3: Array of objects

The **objects** defined with **curly brackets** can also be elements in an **array**. Let's modify our previous example for including additional information on the **type** of phone number. Now, the phone number will have two attributes: the **number** and the **type**

```json
{
    "Firstname": "Troll",
    "Lastname": "Face",
    "age": 20,
    "phoneNumber": [
      {"number": "1111", "type": "home"},
      {"number": "333", "type" : "office"}
    ]
}
```

We **change** the program for **printing** the new information on the console

```python
import json
import termcolor

# -- Open the json file
f = open("person.json", 'r')

# Read the data from the file
# Now person is a dictionary with all the information
person = json.load(f)

# Print the information in the object
print()
termcolor.cprint("Name: ", 'green', end="")
print(person['Firstname'], person['Lastname'])

termcolor.cprint("Age: ", 'green', end="")
print(person['age'])

# Get the phoneNumber list
phoneNumbers = person['phoneNumber']

# Print the number of elements int the list
termcolor.cprint("Phone numbers: ", 'green', end='')
print(len(phoneNumbers))

# Print all the numbers
for i, num in enumerate(phoneNumbers):
    termcolor.cprint("  Phone {}:".format(i), 'blue')

    # The element num contains 2 fields: number and type
    termcolor.cprint("    Type: ", 'red', end='')
    print(num['type'])
    termcolor.cprint("    Number: ", 'red', end='')
    print(num['number'])

```

**Run it**. This is the result:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/json-04.png)

### Exercise 1

Modify the **person.json** file. Add **two more people** (fake people) using the same attributes (Tip: You should create and array of people). Change the python program for printing the information of all the people. Initially it should print the **total number of people** in the database

The **output** should be something like this:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/json-05.png)

# API Rest

The **web** was initially created for humans: we can get html pages with images, information and so on. However, many web servers have another **interface** for the **applications** to connect and get data, using the **HTTP protocol**. A very extended interface is the **API Rest**. The clients (Apps) **request information** to the servers. The latter return that information as **json files**

### Example 4:  JSON server

Let's create a **server** with a special **entry point** called **/listusers**. When the client request that resource, the server will return a json file with all the users. For this example, our list will only have one user: the same that we used for the examples 1 to 3 (trollface)

The **server** is exactly the same than the servers we have been programming so far, but when the /listuser is requested, instead of an html file, what will be returned is the **person.json** file. It will be very important to set the **Content-Type** header to **application/json**

When the **main page** is requested, the server will return the **index.html** file, with information about its API REST

This is the server's **code**

```python
import http.server
import socketserver
import termcolor

# Define the Server's port
PORT = 8001


# Class with our Handler. It is a called derived from BaseHTTPRequestHandler
# It means that our class inheritates all his methods and properties
class TestHandler(http.server.BaseHTTPRequestHandler):

    def do_GET(self):
        """This method is called whenever the client invokes the GET method
        in the HTTP protocol request"""

        # Print the request line
        termcolor.cprint(self.requestline, 'green')

        # -- Parser the path
        list_resource = self.path.split('?')
        resource = list_resource[0]

        if resource == "/":
            f = open("index.html", 'r')
            code = 200
            # Read the file
            contents = f.read()

            content_type = 'text/html'

        elif resource == "/listusers":
            f = open("person.json", 'r')
            code = 200
            # Read the file
            contents = f.read()
            content_type = 'application/json'
        else:
            f = open("error.html", 'r')
            code = 404
            # Read the file
            contents = f.read()
            content_type = 'text/html'

        # Generating the response message
        self.send_response(code)  # -- Status line: OK!

        # Define the content-type header:
        self.send_header('Content-Type', content_type)
        self.send_header('Content-Length', len(str.encode(contents)))

        # The header is finished
        self.end_headers()

        # Send the response message
        self.wfile.write(str.encode(contents))

        return


# ------------------------
# - Server MAIN program
# ------------------------
# -- Set the new handler
Handler = TestHandler

# -- Open the socket server
with socketserver.TCPServer(("", PORT), Handler) as httpd:

    print("Serving at PORT", PORT)

    # -- Main loop: Attend the client. Whenever there is a new
    # -- clint, the handler is called
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        print("")
        print("Stoped by the user")
        httpd.server_close()

print("")
print("Server Stopped")

```
This is the **index.html** file:

```html
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>API REST</title>
</head>
<body>
    <p>JSON Server. My API REST is: </p>
    <ul>
        <li>GET listusers</a></li>
        <p>Get the list of all my users</p>
        <a href="listusers">Test</a>
    </ul>
</body>
</html>
```

When the **/listusers** resource is requested, the json file is sent to the browser and we will see this:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/api-rest-01.png)

## HTTP.client python library

The python **HTTP.client** library allow us to implement python clients **easily**. This is an example of use. The client is **requesting** the main page (/) from the server, and printing the data on the console

```python
# -- Example of a client that uses the HTTP.client library
# -- for requesting the main page from the server
import http.client

PORT = 8001
SERVER = 'localhost'

print("\nConnecting to server: {}:{}\n".format(SERVER, PORT))

# Connect with the server
conn = http.client.HTTPConnection(SERVER, PORT)

# -- Send the request message, using the GET method. We are
# -- requesting the main page (/)
conn.request("GET", "/")

# -- Read the response message from the server
r1 = conn.getresponse()

# -- Print the status line
print("Response received!: {} {}\n".format(r1.status, r1.reason))

# -- Read the response's body
data1 = r1.read().decode("utf-8")

print("CONTENT: ")

# -- Print the received data
print(data1)

```

**Run** the previous server (json-server) and **execute** the client. In the client's console you should see something like this:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/api-rest-02.png)

**Change** the requested resource to **/listusers** and **execute** the client again. What you get now is:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/api-rest-03.png)

## Reading the JSON object from the client

Now we are ready for implementing a **client** that connects to the server through its **REST API**. It should read the **JSON data** and print it on the console. We will use as an example the previous server and print the list of users:

```python
# -- Example of a client that uses the HTTP.client library
# -- for requesting a JSON object and printing their
# -- contents
import http.client
import json
import termcolor

PORT = 8001
SERVER = 'localhost'

print("\nConnecting to server: {}:{}\n".format(SERVER, PORT))

# Connect with the server
conn = http.client.HTTPConnection(SERVER, PORT)

# -- Send the request message, using the GET method. We are
# -- requesting the main page (/)
conn.request("GET", "/listusers")

# -- Read the response message from the server
r1 = conn.getresponse()

# -- Print the status line
print("Response received!: {} {}\n".format(r1.status, r1.reason))

# -- Read the response's body
data1 = r1.read().decode("utf-8")

# -- Create a variable with the data,
# -- form the JSON received
person = json.loads(data1)

print("CONTENT: ")

# Print the information in the object
print()
termcolor.cprint("Name: ", 'green', end="")
print(person['Firstname'], person['Lastname'])

termcolor.cprint("Age: ", 'green', end="")
print(person['age'])

# Get the phoneNumber list
phoneNumbers = person['phoneNumber']

# Print the number of elements int the list
termcolor.cprint("Phone numbers: ", 'green', end='')
print(len(phoneNumbers))

# Print all the numbers
for i, num in enumerate(phoneNumbers):
    termcolor.cprint("  Phone {}:".format(i), 'blue')

    # The element num contains 2 fields: number and type
    termcolor.cprint("    Type: ", 'red', end='')
    print(num['type'])
    termcolor.cprint("    Number: ", 'red', end='')
    print(num['number'])

```

**Run** the json server and **execute** the client. This is what should be obtained:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/api-rest-04.png)

Congrats! You've read your first **remote json object**!!

## Exercise 2

Modify the server for returning the **json file** created on the **Exercise 1**, with the information of 3 people. Modify the client for printing the information of all the people received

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
