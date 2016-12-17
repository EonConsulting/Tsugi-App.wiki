Tsugi has some available tools preconfigured such as a Map tool,Autograder.You can got about these by cloning the repo. 

------
Assuming you have already set up and configured Tsugi

```
cd tsugi
git clone https://github.com/csev/tsugi-php-mod mod

```
Make sure to rerun the Admin / Database Upgrade step to create the tables for for the new modules.

***Tsugi sample code***

- These are relatively short bits of code that you can look at as you write your own Tsugi Module.

```
cd tsugi
git clone https://github.com/tsugiproject/tsugi-php-samples

``

### Tsugi Developer Exercises - This is a set of exercises of increasing difficulty suitable for a class or workshop. Working solutions are provided online. Source code for working solutions is only available to inctructors that contact Dr. Chuck.

```
cd tsugi 
git clone https://github.com/tsugiproject/tsugi
```
### Sample Tsugi Module - Copy this if you want to start a fresh Tsugi Module from scratch. If you are building a new tool from scratch, you should build it as a "Tusig Module" following all of the Tsugi style guidance, using the Tsugi browser environment, and making full use of the Tsugi framework. This repository contains a basic "Tsugi Module" you can use as a starting point.

```
cd tsugi 
git clone https://github.com/tsugiproject/tsugi-php-exercises
```

### Sample Tsugi-Enabled Application - You can also use Tsugi as a library and add it to a few places in an existing application. This repository contains sample code showing how to use Tsugi as a library in an existing application.

Each of these repositories contain instructions on how to install, configure, and hook each of these applications into your Tsugi instance. Once you install a new module or modules, you will need to re-run the Admin / Database Upgrade process to create the new tables required by the new applications.

Someday we will build a UI that can install these modules - but for now you must check them out and link them into Tsugi to function.

```
cd Tsugi 
git clone https://github.com/tsugiproject/tsugi-php-standalone

```