* **Goals**:
  * TODO
* **Duration**: 2h
* **Date**: Week 8: Tuesday, March-19th-2019
* This session consist of the teacher's **guidelines** for driving the Lecture, following the learn by doing approach

# Contents

* [Introduction](#introduction)
* [JSON format](#json-format)
  * [Example 1: Reading the person's info from python](#example-1-reading-the-persons-info-from-python)
* TODO
* [Exercises](#exercises)
* [Authors](#authors)
* [Credits](#credits)
* [License](#license)

# Introduction

TODO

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

We use the **curly brackets {}** to indicate that it is an **object**
Let's save this information in the **person.json** file, and open it with the **browser**. All the **fields** will be displayed in different colors

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/json-01.png)

## Example 1: Reading the person's info from python

Let's learn how to read that information from our python programs. We will use the **json python library**

Our program will open the **person.json** and create the **person** variable with all the data. Then the information is **printed** on the **console**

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
```

**Execute** the program. You should see this information on the console:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s17-json/json-02.png)

Congrats! You've read your first **JSON file** from python!

TODO

# Exercises

TODO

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
