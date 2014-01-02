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


How the basic test works is it reads a line of the text file, corresponding to a browser/OS combination, then runs the test on that specific combination. When the test ends, assuming no errors have occurred,  SharpSauce will move onto the next line and run the same test on the new combination. This process continues until the program reaches the end of the file. So if you have one combination in the text file and run the test, it will run the test on that combination. If you have five combinations, then it will run the same test on all five combinations in the order they are in the file.
Now let's discuss what a Browser/OS combination looks like.

<h2>Browser/OS Combinations</h2>
A browser/OS combination is a string of characters that represent a browser and operating system that SauceLabs should run a test in. If you open a text file with "OS-Browser-Combo" in the name you should see something like: 
<br>
gc31win7
<br>
This is the general form that a browser/OS string will take: [browser][browser version (number)][OS]. In the above example gc is the browser (Google chrome), 31 is the browser version and win7 is the operating system (Windows 7). There is a dedicated guide found [here](https://github.com/simnova/SharpSauce/wiki/Browser-Operating-System-Combinations-Guide) for referencing supported browser/OS combinations.


<h2>Booleans and You</h2>
Let's switch gears here and discuss that "Return True;" statement in the TutorialDemoTestCase. First, a little background on the TutorialDemoTestCase. This test case is a procedure, meaning it must return something before it can be completed. That 'something' is the variable type, which is defined right before the name "TutorialDemoTestCase". The variable type is "bool". Bool is short for Boolean. A Boolean is a variable that has one of either two values, true or false. Right now the TutorialDemoTestCase always returns true. This doesn't reflect real test scenarios, because we want the value to change to either true or false based on the results of the test. With that in mind, let's look at how to change the result based on your test.

<h2>Verifying Test Results</h2>
Looking at the tutorial, the test clicks the link to the Selenium website, but never verifies that the page actually loads. Let's add some code to rectify that mistake. A good way to check if the page has loaded would be to check the title of the webpage. Currently, the best way to do this would be to add these lines before "return true;":

wait.Until(ExpectedConditions.ElementExists(By.Linktext("Browser Automation")));
<br>
String expectedTitle = "Selenium - Web Browser Automation";
<br>
bool results = driver.Title == expectedTitle;

and change "return true;" to "return results;". 
<br>
Great. So, now, what did we just do? The first line is another wait command. This command specifically waits for an element found on the Selenium home page. The first of the remaining two lines we just added create a string variable that represents what we expect the webpage title to be. The second line compares the actual webpage title (that is the driver.Title part) and the expected title. If they match, then results becomes true, if they don't then results becomes false. Return results then returns whatever value results is and gives it to ExampleTestRemote.


<h2>Parallel Tests Vs. Sequential Tests</h2>
You may have noticed that below the ExampleTestRemote() method there is another method called ExampleTestRemoteParallel. These two methods accomplish the same thing, but behave very differently. ExampleTestRemote completes its tests sequentially, meaning that it goes down the list of browser/OS combinations one at a time, as in "in sequence". It completes a test for one combination, then moves on to the next. ExampleTestRemoteParallel runs the tests in parallel. This means that the same test is run on multiple browser/OS combinations at the same time. Because multiple tests are run at the same time, running tests in parallel is an effective way to cut down the overall run time of a test suite. The number of tests that can run in parallel depends on your Sauce Labs account. If you have a free account you will only be able to run two tests at the same time. Although, Sauce Labs will sometimes run more than two tests in parallel for unknown reasons. Upgrading your Sauce Labs account can allow you to reliably run as many as 10 tests in parallel.
<br>
Since running a test in parallel accomplishes the same thing as a sequential test, and the overall test time is cut down significantly, why have two different methods to accomplish the same thing? Well, the truth is that both methods have their own unique pros and cons and you may wish to use one over the other in different situations. While parallel tests are faster in real time, you get billed the same as if you were running a test sequentially in Sauce Labs. This is because each test is run on a new virtual machine, regardless of if the test is run in parallel or sequence. You are billed for the time you use each virtual machine, and since one test is run per virtual machine, you are billed for how long each individual test takes. The big advantage to parallel tests is reducing the overall time to run a test suite. Sequential tests have a few small advantages over parallel tests, though.
