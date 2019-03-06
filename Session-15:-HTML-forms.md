* **Goals**:
  * Learn how to create simple forms in HTML
  * Learn how to send information from the client to the server using the GET method
* **Duration**: 2h
* **Date**: Week 8: Tuesday, March-12th-2019
* This session consist of the teacher's **guidelines** for driving the Lecture, following the learn by doing approach

# Contents

* [Introduction](#introduction)
* [Our first form](#our-first-form)
* TODO
* [Authors](#authors)
* [Credits](#credits)
* [License](#license)

# Introduction

The **clients** can not only **request** resources from a web server, but also **submit data** to them. For sending information from the client to the server we use the **html forms**

# Our first form

Let's create our first simple form: Just a **text box** with a submit button. We will use it to send a **text message** to our **echo server**. This is the HTML code:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>FORM 1</title>
  </head>
  <body>
    <form action="eco" method="get">
      Message to send to the server: <br>
      <input type="text" name="msg">
      <input type="submit" value="SEND">
    </form>
  </body>
</html>
```

If you **open** it in the **browser** you will see:

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s15-html-forms/form-01.png)

We have created **two inputs**. Each input is define with the **\<input\> html tag**. With the **attribute type** we define how is the input. The first one is a **text input**. The second one is a button for **submitting** the information

The text input has been named as **msg**. Also notice the **action attribute** on the **form tag**. Their value is "eco". This means that when the **submit button** is pressed, the client will emit a request message for the **/eco** resource

(Picture)

TODO

# Exercise x

TODO

# Credits

* [Alvaro del Castillo](https://github.com/acs). He designed and created the original content of this subject. Thanks a lot :-)

# License

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Links

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
