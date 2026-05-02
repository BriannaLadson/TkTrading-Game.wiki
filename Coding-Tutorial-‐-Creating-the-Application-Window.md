# Introduction
<img width="720" height="405" alt="1_e6oP7nFwBNuH3UuNvySs1Q" src="https://github.com/user-attachments/assets/aa09ff9c-9763-43ca-96df-60467d361b5e" />

In this guide, we'll being building our trading game by creating the main window in Python Tkinter. By the end of this tutorial, our window will:
* Have a title
* Open in full screen
* Remain open until the user closes it


***

## Create main.py
<img width="720" height="405" alt="1_LGO6uWxlWD2jzRVy9pTHbg" src="https://github.com/user-attachments/assets/8164e3fe-30a5-4b6b-8af1-0adbf688b346" />

The first step is to create a **.py** file called **main.py**. It’s named that because it serves as the main entry point for the game.

***

## Import Tkinter
Next, we’ll import Tkinter so that we can access all of its classes and functions directly.

```
from tkinter import *
```

***

## Creating the Root Window
Then, we’ll create a class for our main window. This class will inherit from **Tkinter’s Tk** class, which gives us access to all the built-in window functionality.

```
class Root(Tk):
     def __init__(self):
          super().__init__()
```

When an instance of Root is created, the **__init__** method runs automatically. Calling **super().__init__()** ensures our window is properly initialized using Tkinter’s built-in behavior.

Then we set the window’s title.

```
class Root(Tk):
     def __init__(self):
          super().__init__()
          self.title("TkTrading Game")
```

And make the window full screen.

```
class Root(Tk):
     def __init__(self):
          super().__init__()
          self.title("TkTrading Game")
          self.state("zoomed")
```

***

## Run the Program
We only want our window to open when this file is run directly, not when it’s imported into another file. To do that, add the following to the bottom of **main.py**:

```
if __name__ == "__main__":
     pass
```

The ```if __name__ == “__main__”:``` check ensures this code only runs when the file is executed directly.

Inside of the if block, we’ll create an instance of the **Root** window.

```
if __name__ == "__main__":
     root = Root()
```

And start the **Tkinter** event loop with **mainloop()**.

```
if __name__ == "__main__":
     root = Root()
     root.mainloop()
```

The event loop keeps the window open and responsive. Without it, the window would open and immediately close.

***

## Complete Code
```
# Imports Tkinter
from tkinter import *

# Window Class
class Root(Tk):
     def __init__(self):
          super().__init__()
          
          # Window Title
          self.title("TkTrading Game")

          # Makes Window Fullscreen
          self.state("zoomed")

if __name__ == "__main__":
     root = Root()
     root.mainloop()
```

***

## Result
<img width="720" height="405" alt="1_sON5JxqjTzkhRcNmJXNfLA" src="https://github.com/user-attachments/assets/2b91bd40-33f7-46c9-9128-306376e7a63f" />

A full screen window with the title **TkTrading Game** should appear when you run the code.

***

## Continue
* [Introduction](https://github.com/BriannaLadson/TkTrading-Game/wiki)

***

## Prefer a Different Learning Style?
If you’d rather take a more self-directed approach, this project is also available as a self-learning guide.

Instead of following step by step, the guide focuses on helping you understand how each system works so you can build it on your own.

* [Introduction](https://github.com/BriannaLadson/TkTrading-Game/wiki)
* [Self-Learning Guide - Creating the Application Window](https://github.com/BriannaLadson/TkTrading-Game/wiki/Self%E2%80%90Learning-Guide:-Creating-the-Application-Window)