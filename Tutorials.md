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
The controller does not have to be extended. Instead we initialize it our self like so `drone = Controller('drone')` the string argument used is the drones ID. You can change a objects ID by using the [rename](https://github.com/KeanBuyst/MCComputers/wiki/Commands#chat-commands) command.

We will create a simple python class called **Button** this class will have a basic hitbox and will be rendered in the constructor.
```python
from mcc import PyApp, Controller
from java.awt import Color

drone = Controller('drone')

class Button:
    def __init__(self,view,color,x,y):
        self.view = view
        self.x = x
        self.y = y
        self.view.drawRect(color,x,y,10,10)

    def isPressed(self,x,y):
        # bounding box
        return self.x <= x <= self.x+10 and self.y <= y <= self.y+10
```
Now we have to create the **App** class so that we can display the buttons and get the player interactions.
```python
from mcc import PyApp, Controller
from java.awt import Color

drone = Controller('drone')

class Button:
    def __init__(self,view,color,x,y):
        self.view = view
        self.x = x
        self.y = y
        self.view.drawRect(color,x,y,10,10)

    def isPressed(self,x,y):
        # bounding box
        return self.x <= x <= self.x+10 and self.y <= y <= self.y+10


class App(PyApp):
    def __init__(self,view):
        PyApp.__init__(self,view)
        self.start = Button(view,Color.YELLOW,view.getWidth()/2-10,30)
        self.stop = Button(view,Color.RED,view.getWidth()/2-10,60)

    def onClick(self,x,y):
        if self.start.isPressed(x,y):
            drone.enable()
        elif self.stop.isPressed(x,y):
            drone.disable(True)
```
We set the `x` and `y` of the buttons to be in the middle of the screen by the usage of half the screens width `-10` for the width of the buttons. With a some what centre height.

We also introduce two new functions `drone.enable()` and `drones.disable(True)`.

There are meny different controller functions.
* `enable()` starts up drone. No functions will work if the drone isn't enabled
* `disable()` and `disable(force)` This will disable the drone. The boolean is if we will force an immediate stop or if it will only stop after all other functions are complete.
* `move()` moves drone 1 block in current direction.
* `destroy()` breaks block infront of it.
* `isAir(direction)` checks if block in direction is air. Only input 1 character.
* `setDirection(direction)` sets the drones direction. Only input 1 character.
  * `'N'` north
  * `'S'` south
  * `'W'` west
  * `'E'` east
  * `'D'` down
  * `'U'` up
* `getDirection()` returns a character representing the direction.
* `turnLeft()` turns drone left. (Doesn't work for **up** or **down**)
* `turnRight()` turns drone right. (Doesn't work for **up** or **down**)
* `hasInventory()` returns true if the controlled object has an inventory.
* `areSlotsFull()` if every slot contains a item it will return true, else false.
* `getAmountOf(material)` gets the amount of a given material in the inventory. (e.g. `IRON_TRAPDOOR`)
* `getMaterialAt(slot)` returns the material at a given slot number. (from 0 up)

Now lets add the function that digs the hole

```python
from mcc import PyApp, Controller
from java.awt import Color

drone = Controller('drone')

def dig():
    for y in range(10):
        drone.setDirection('D')
        drone.destroy()
        drone.move()
        drone.setDirection('N')
        for x in range(5): # 5x2 cause 2 for loops
            for z in range(10):
                drone.destroy()
                drone.move()
            drone.turnLeft()
            drone.destroy()
            drone.move()
            drone.turnLeft()
            for z in range(10):
                drone.destroy()
                drone.move()
            drone.turnRight()
            drone.destroy()
            drone.move()
            drone.turnRight()
        # Homing
        drone.setDirection('E')
        for h in range(10):
            drone.move()
        

class Button:
    def __init__(self,view,color,x,y):
        self.view = view
        self.x = x
        self.y = y
        self.view.drawRect(color,x,y,10,10)

    def isPressed(self,x,y):
        # bounding box
        return self.x <= x <= self.x+10 and self.y <= y <= self.y+10


class App(PyApp):
    def __init__(self,view):
        PyApp.__init__(self,view)
        self.start = Button(view,Color.YELLOW,view.getWidth()/2-10,30)
        self.stop = Button(view,Color.RED,view.getWidth()/2-10,60)

    def onClick(self,x,y):
        if self.start.isPressed(x,y):
            drone.enable()
            dig()
        elif self.stop.isPressed(x,y):
            drone.disable(True)
```
Now see if you can improve on my dig function (make it gravel or sand resistant) or try change the dimensions of the hole. If you are looking for a challenge, try and make the drone home back to were is started when you press stop.
 