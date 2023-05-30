# Getting Python ACT-R Running on Your Computer

## Running Python ACT-R with Google Colab (work in progress)
https://sites.google.com/view/ccmr

## Check to see if you have Python3 installed on your machine
To check to see if you already have Python ACT-R on your computer, search for this file: imaginal.py
If it's there, you probably already have it installed. (To search for a file, on Windows hit the windows key, and on Mac hold down the command key and hit space. Then, type whatever filename you're searching for.)

Install Python on your system (Python is a programming language). Make sure it's Python 3. To do that, type
```
python3 --version
```
If it returns some version of Python 3, such as Python 3.9.1, then you already have the right version of Python installed on your machine, and you can skip to the installing Python ACT-R part. Please note that this version of Python ACT-R does not run on Python 3.11 or higher.

## Installing Python3 on your machine.

There are two ways to do it. If you're an experienced programmer, use the pip instruction below. Else you can direct download, which will be described after. 
 
Here is a link to instructions on how to install Python: https://realpython.com/installing-python/

<details>
  <summary>Installing Python on Windows</summary>
  
  On Windows you can check to see if you have the right version or Python by going to the command prompt and typing 'python --version'. See below for how to get a windows command prompt.

  If the version is 2, you should upgrade to version 3. 

  If you go to the Python Windows download page, you can install the windows installer. You might have to restart the computer to get it to take. 
***
</details>

<details>
  <summary>Installing Python on a Mac</summary>
  
  You can check to see if you have the right version or Python by going to the terminal (command-space; type 'terminal'; hit enter) and typing 'python --version'. See below for how to get a windows command prompt.

  If the version is 2, you should upgrade to version 3. 

  If you go to the Python Mac download page, you can install the Mac installer. You might have to restart the computer to get it to take. 

The type 'python3 --version' and you should have some version of Python 3 returned.

Now you're going to want to make Python3 your default python when you use the 'python' command. 
See instructions here https://opensource.com/article/19/5/python-3-default-mac

***
</details>


### Installing Python ACT-R on Your Computer

Once Python 3 is installed, go to a command line. 

<details>
  <summary>Get a Command Line on a Mac</summary>
  press command-space and type `terminal` Hit Enter. 
</details>

<details>
  <summary>Get a Command Line on Windows</summary>
  On **Windows**, hit the windows button and type `cmd`. Then start the application Command Prompt. 
***
</details>

<details>
  <summary>Get a Command Line on Linux</summary>
  On Ubuntu and many other systems, there is a small terminal icon on the left side of the screen for you to click. If that doesn't work you can try Cntl+Alt+t 
***
</details>
 
 

This will open a command line. 
Type `pip python_actr`

If that doesn't work, try `pip3 python_actr`

If you want to use the direct download, go to the main repository page at 
https://github.com/CarletonCognitiveModelingLab/python_actr

Go to the green "code" button and click the dropdown menu. Select Download Zip. 
Save the zip file somewhere. You might want to put it in your programming folder or something, but it can work on the desktop, too. 

Double-click the zip file to unzip it. Then drag the original zip file to the trash. 