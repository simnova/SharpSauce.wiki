Before you read this, it might be in your best interest to look at the [Using Selenium IDE](https://github.com/simnova/SharpSauce/wiki/Using-Selenium-IDE) page.

<h2>Introduction</h2>
Congratulations on downloading SharpSauce. This page is meant to help people new to SharpSauce and Sauce Labs in general successfully run their test scripts in Sauce Labs. This page assumes that you have a test script exported to your preferred programming language, and that you have downloaded the SharpSauce library, and opened the project in Visual Studio. So without further ado, let's get started.

Note: Images too small? They are available (in their original size) in the wiki images folder found in the SharpSauce project.

<h2>Getting Started</h2>

![GettingStarted1](https://raw.github.com/simnova/SharpSauce/master/wiki%20Images/GettingStartedBaseImg.png)

When you open the project you should get a window looking like something above. The only thing you may be missing is the Test Explorer panel on the left. If you are missing that panel, simply go to Test -> Windows -> Test Explorer. 

Now over in panel to the right (Solution Explorer) un-collapse the "ExampleTestProject" item. This should reveal a list of subitems related to the project. At the bottom should be a file called UnitTest3.cs Click on that. Your screen main panel should now be populated with the code from UnitTest3.cs.

![GettingStarted2](https://raw.github.com/simnova/SharpSauce/master/wiki%20Images/GettingStartedImg2.png)

Find the private constant strings UserName and AccessKey. These variables are meant to store your Sauce Labs username and access key. You can find your access key at the bottom of the "Activity" pane on your Sauce Labs home page. You need to put your username and access key in the quotations.

Now scroll down to the code that says [TestMethod]. This is the method that will run your test. I will briefly go over how this code works.

<h2>Understanding How it Works</h2>
![UnderstandingHowitWorks1](https://raw.github.com/simnova/SharpSauce/master/wiki%20Images/GettingStartedImg3.png)

The first thing the method "ExampleTestRemote()" does is read all the lines in the given text file. The file (OS-Browser-Combo-San.txt, in this case) resides in the SharpSauce\ExampleTestProject\bin\Debug folder. The file contains three browser/OS combinations for Sauce Labs to test. (san means three in Japanese!) Next, the method configures a new test for each line in the file, since each line represents a browser/OS combination it is essentially creating a new test for each combination. The only code you will change here would be TestName, ScreenResolution, Timeout, BuildNumber, and Tags.

TestName: The testname is what Sauce Labs will call your session. SharpSauce will automatically append " on [browser/OS combination]" to the end of your testname.
 
ScreenResolution: This tells Sauce Labs what to set the screen resolution as. For now, don't worry about this.

Timeout: This tells Sauce Labs how long to wait for a command before giving a timeout error. By default it is set to 30 seconds.

Buildnumber: The build number is simply a number that corresponds to the build of your test. You can leave this blank, or even delete this line. It simply is for convenience of organizing your tests.

Tags: Like build numbers, tags are optional as well and provide more information about your tests, and giving you more information to organize your tests by.

The last piece of code that isn't commented out is "var results = sauceLabs.RunRemoteTestCase(driver, TutorialDemoTestCase)" This line runs the TutorialDemoTestCase procedure, which is where your test script code will reside.

Now look at the TutorialDemoTestCase procedure. This is where you will be placing your test scripts. There is already an example test script in place. What the script will do is navigate to Google (The baseURL variable was defined as https://www.google.com/ at the top of UnitTest3.cs), Search for "Selenium", then click on the "Selenium - Web Browser Automation" link.

<h2>Run the Test</h2>
![RuntheTest1](https://raw.github.com/simnova/SharpSauce/master/wiki%20Images/GettingStartedImg4.png)

Press the F6 key. This will build the solution. Now, navigate to the Test Explorer panel and right click on ExampleTestRemote. It may be collapsed under Slow > 1sec. Select Run test. This should start the test in Sauce Labs. You will see on your home page that a new Session is being run. In anywhere from 15-20 seconds, the test should be completed.

<h2>The Next Step</h2>
Now that you have run your first test, this concludes the first part of the SharpSauce tutorial. In part 2, we will look at how to put your own scripts into SharpSauce.
Click [here](https://github.com/simnova/SharpSauce/wiki/Using-Your-Test-Scripts-in-SharpSauce-%5BPart-2%5D) to move on to part 2