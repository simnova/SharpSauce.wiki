<b>STOP!</b> before you read any further, you may wish to read [part 1](https://github.com/simnova/SharpSauce/wiki/Getting-Started-and-Running-Your-First-Test--%5BPart-1%5D), and/or  [part 2](https://github.com/simnova/SharpSauce/wiki/Using-Your-Test-Scripts-in-SharpSauce-%5BPart-2%5D), if you haven't already.

<h2>Introduction</h2>
So, now you have run a successful test in Sauce Labs and seen how to put in your own tests. However, your tests are likely more complicated than simply searching a word in Google. You probably want to run your tests across multiple browsers and verify that something has happened in the browser. Thankfully, this page is dedicated to teaching about the more advanced features of SharpSauce.

<h2>Text Files and You</h2>
You may recall in part 1 that SharpSauce gets the desired browser/OS combinations from a text file. These text files should reside in the Debug folder of your project. An example path would be :

SharpSauce\ExampleTestProject\bin\Debug 

Where "ExampleTestProject" is the name of the project. Several text files already exist that relate to browser/OS combinations, these files are the ones with names that start with "OS-Browser-Combo". If you wish to modify any of these files simply open them with notepad or some form of text-editing program. You may also wish to create your own text files. These files can be named whatever you want. You do not need to have "OS-Browser-Combo" in the name. Just remember: when you call the file in the code, you will need the full name, including the extension. 

This is the line that looks for the text files: 
string[] lines = System.IO.File.ReadAllLines("OS-Browser-Combo-San.txt");

In the example, "OS-Browser-Combo-San.txt" is the file name. If you had another text file that you wanted to read called, say, "AnExampleTextFile.txt" you would replace "OS-Browser-Combo-San.txt" with "AnExampleTextFile.txt". 
Any text files you create should have this format:

[Browser/OS combination]
<br>
[Browser/OS combination]
<br>
.
<br>
.
<br>
.
<br>
[Final Browser/OS combination]

Now let's discuss what a Browser/OS combination looks like.

<h2>Browser/OS Combinations</h2>
A browser/OS combination is a string of characters that represent a browser and operating system that SauceLabs should run a test in. If you open a text file with "OS-Browser-Combo" in the name you should see something like: 
<br>
gc31win7
<br>
This is the general form that a browser/OS string will take: [browser][browser version (number)][OS]. In the above example gc is the browser (Google chrome), 31 is the browser version and win7 is the operating system (Windows 7). There is a dedicated guide found [here](https://github.com/simnova/SharpSauce/wiki/Browser-Operating-System-Combinations-Guide) for referencing supported browser/OS combinations.
