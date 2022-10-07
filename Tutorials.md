All scripts have to be written in python. MCComputers doesn't use **CPython** as its interpreter. It instead uses **Jython** as its interpreter. **Jython** doesn't differ much if at all from the **CPython** interpreter. In other words **Jython** and **CPython** syntax are almost identical apart from a few key differences. For more information on the **Jython** syntax, visit [here](https://jython.readthedocs.io/en/latest/LangSyntax/#).

This tutorial will not teach you python and it would be preferred if you have some prior python knowledge. Python's documentation can be found [here](https://docs.python.org/3.7/tutorial/index.html).

# Setup
First you need to create your file within your MC computer.
This can be done by running the command `f create myScript.py`.
Remember file types are imported. Don't forget the `.py`

After you have created the file in your MC computer. You may also create a file inside your IRL (in real life) computer.
To write the code inside. You may also just write the code directly into a pastebin if you wish.

## Pastebin
After you have written this code into any file. You must save the code into a [pastebin](https://pastebin.com/) to upload it into a MC file.

Once you have pasted your code into the pastebin. You must use the pastebin command in the terminal of your MC computer to upload the contents of the pastebin into a file you have created. Minecraft computer commands can be found [here](https://github.com/KeanBuyst/MCComputers/wiki/Commands).

# Basic Terminal App
This is the most basic type of application that can be created.
This is no different to every basic python application.

In this tutorial we will be showcasing a basic multiplication between two numbers (x & y) and printing it to the screen.

```python
x = 12
y = 67
z = x * y
print(z)
```  
**x** and **y** are set to `12` and `67`.

Then they are multiplied and put into a variable called **z**.
We then output the value of **z** to the screen.

After your file now has your code imported into it. You may execute the file by running `py {filename}`

# Basic App
Now that you know how to upload your code into the computer and execute it. We can start with a more advanced topic.

The difference between terminal applications and Apps is that apps have a graphical part that the code can interact with.

***

In this tutorial we will be creating a visual application that you can interact with. We will use chat based interactions for this application.

First you will have to import a class from `mcc`. This is done by using the import statement within python. `from mcc import PyApp`. This will import the PyApp class that you have to extend with a class named `App`.

Once you have created the class and imported the PyApp class it will look something like this

```python
from mcc import PyApp

class App(PyApp):

``` 
The class has to be called `App` otherwise it will not recognise that you are creating a **App** not a **Terminal App**.

Now we have to create the constructor to initialize the class.
```python
from mcc import PyApp

class App(PyApp):
    def __init__(self,view):
        PyApp.__init__(self,view)
``` 
All the function the class contains which you may override.
* `onRender(self)` get called every time the screen gets refreshed.
* `input(self,text)` gets called when a chat command gets sent to the computer. (Only authorized users)
* `onClick(self,x,y)` gets called when a player clicks on the screen. Gets almost exact pixel location of click (All users)
* `onClose(self)` gets called when the application ends. This is done by typing `end` while connected to computer

For this application we will only override `input`.
As shown below.
```python
from mcc import PyApp

class App(PyApp):
    def __init__(self,view):
        PyApp.__init__(self,view)

    def input(self,text):
```
With the `self` variable we can access the `view` of the screen. This allows us to call drawing functions.

All drawing functions
* `setPixel(x,y,color)`
* `getPixel(x,y)`
* `drawRect(color,x,y,width,height)`
* `fill(color)`
* `drawText(text,x,y)`
* `getWidth()`
* `getHeight()`

There is also a more complex methord know as `shiftUp(amount)` this allows you to shift all the pixels in the screen up by a given amount.

Lets for this basic program make the screen turn red once you input any text. For this we will have to import the `java.awt.Color` class. Other Java classes can also be imported but they must be in the permit list in the config.
```python
from mcc import PyApp
from java.awt import Color

class App(PyApp):
    def __init__(self,view):
        PyApp.__init__(self,view)

    def input(self,text):
        self.view.fill(Color.RED)
```

# Basic Drone Controller App  
Now that you have an basic understanding of the way Apps work. We will be creating and App that can start and stop a drone while digging a hole.

For this we will have to import the **Controller** and the **PyApp** from **mcc**. As shown here `from mcc import PyApp, Controller`.
The controller does not have to be extended. Instead we initialize it our self like so `drone = Controller('drone')` the string argument use is the drones is. You can change a objects ID by using the rename command  