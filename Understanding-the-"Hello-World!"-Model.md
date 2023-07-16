At this point you should have successfully run the "Hello World!" model in Python ACT-R. If not, go back to [Running "Hello World!" in Python ACT-R](https://github.com/CarletonCognitiveModelingLab/python_actr/wiki/Running-%22Hello-World!%22-in-Python-ACT-R)

In this lesson, we will go over the code in this model so you understand it. If you don't know how to program any Python, that's fine, this tutorial will tell you what you need. If you already know Python, please understand that in Python ACT-R many normal Python functions have been redefined, so things might not always work the way you are used to. 

You should have already downloaded the code, but if not, here it is: 

[Hello World! Python ACT-R code](https://github.com/CarletonCognitiveModelingLab/python_actr/blob/847b8967b2bee988dad5a98a3463c098fe366fdf/python_actr/tutorial_code/hello_world.py#L9)


# The First Line
Let's look at line 1.
```
from python_actr import *              ## Imports the code you need to run Python ACT-R
```

This code goes at the beginning of every model. It tells the Python interpreter that this file is a Python ACT-R model and it should use Python ACT-R to run it. It means "use all of the code from python_actr." The "*" means "everything."

After that you see 
'''
\#\# Imports the code you need to run Python ACT-R
'''
This is known as a "comment." it is text that is there to help the programmer/modeller understand the code, but the computer ignores it. When you see a "#", the rest of the line is a comment. 

There is another use for comments, and that is to "comment out" code. That is, while you are debugging you might want to keep a line of code around, but not have it interpreted for now. You put a "#" before it, and it renders that line a comment. 

Because these are different uses of the comment feature, sometimes you will see a single "#" for commenting out code, and "##" for comments that are not code and are there for explanation.

# Lines 3-4
Lines three and four are these:
```
class MyAgent(ACTR):                   ## Each agent will be an instance of the class MyAgent,
                                       ##    which is a subclass of the class ACTR
```

Python ACT-R is written with an "object-oriented" programming style. This means there are categories, called classes, and members of those categories, called instances. 

In this case, we are defining a class called "MyAgent" that inherits the properties of something called "ACTR." We won't worry about this "ACTR" parent class. 

On line 13 we will make an instance of this class, called tim. But for now, we are just going to specify what is true for all instances of this class. 
