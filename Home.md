Welcome to the Python_Notepad wiki!
Here I am introduce you with my first Python Text Editor.
The module I'm using here for the GUI programming is pythons built-in tkinter module.
First we have to import the modules that we're going to use in program. So, we use **tkinter**.
Second we also going to import TK file dialogue module which helps in doing OPEN and SAVE file dialogues.
Next we are going to create a variable called filename. Now, we have to use functions for our programs.
First function is for creating newfile and here we can use our variable. It is sets on Untitled because whenever you will create new file it always name untitled. Next, step is to creating textbox for writing the text. Here the **0.0** are the lines and columns. 0 shows the very first line of first column. Next, we are going to write save file function. In this function a file is open in write mode. This function stores all the text from your text box and then opens the file with the file name. Our next function is saveAs(); so here the first line under this function are set on opening text file or saving as text file.Next, t.rstrip() use to cutting off all white space underneath the text that we write into the file. Next, `showerror()` shows that we have any error in our text editor. openfile() is used to open some text file using your text editor. In our program **text.delete** is used to include all the text in text editor.
Now we are moving to text editor window:
Here we can set our text editor name, height , width.
Next is showing the text box style.
Now we have to create a menubar for our text editor so that we can set the saveAs, openfile etc buttons.
`filemenu_add_command` directly do the function which we can write above. The all four function will do their work when you use menubar.
`filemenu_add_separator()` shows the distance between the menubar options.
Config command is used to display the menu content.

http://effbot.org/tkinterbook/menu.htm
The above link will show you TKinter widgets.

How to compile the program-

To compile your program in linux OS.
1. You have to install Python in your PC through terminal or any sites.
2. After installing also install tkinter software which is python-tk package
3. Now open any text editor to write your codes like Atom, Sublime text etc.
4. After writing a code save it with specific name with .py extension.
5. Compile it with some python software if you have.
6. If you want to compile it in terminal then first chanege the directory where your file is saved.
7. Now you have to type ``python file_name`` with extension. For eg. ``python textEditor.py``
8. If your code is error free it will compile and will show your Notepad.