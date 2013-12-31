Before you read this page you may want to look at the [Using Selenium IDE](https://github.com/simnova/SharpSauce/wiki/Using-Selenium-IDE) and the [Getting Started (Part 1)](https://github.com/simnova/SharpSauce/wiki/Getting-Started-and-Running-Your-First-Test--%5BPart-1%5D) pages. 

<h2>Introduction</h2>
Starting off from the end of Part 1, we have a test that runs successfully in Sauce Labs. However, it would be more beneficial to know how the initial test was created and how to substitute our own test scripts in for the default script.

<h2>Inserting Selenium Test Scripts</h2>
Let's go back in time before we had code for the TutorialDemoTestCase, and see how we put a script in there.

![InsertTestScript1](https://raw.github.com/simnova/SharpSauce/master/wiki%20Images/InsertingTestScript1.png)

As mentioned in the Using Selenium IDE page, you can export test cases that you make in Selenium as tests in a variety of languages. For the purposes of this tutorial, the selenium test was exported as C# webdriver. When you export the test you will need to save it somewhere. It is recommended that you save it in the SharpSauce\[Name of your test project] folder. In this case, I named the exported script "liteTest.cs" and saved it in SharpSauce\ExampleTestProject. 

![InsertTestScript](https://raw.github.com/simnova/SharpSauce/master/wiki%20Images/InsertingTestScript2.png)

Now you will want to right click on the project name in Visual Studio (ExampleTestProject) and select add -> Existing Item. In this case we will select LiteTest.cs. Now it is added to our project. Selecting the LiteTest.cs item in the Solution Explorer shows us the code. You may note that there are a lot of errors present. This is fine. We will resolve those errors shortly.

<h2>Making Use of the Test Script</h2>

![InsertTestScript3](https://raw.github.com/simnova/SharpSauce/master/wiki%20Images/InsertingTestScript3.png)

Find the method under the [Test] declaration. In our case it is TheLiteTest() method. This is the code that we will insert into our UnitTest3.cs code. Simply copy the code inside the test and paste it into the TutorialDemoTestCase as shown.

![InsertTestScript4](https://raw.github.com/simnova/SharpSauce/master/wiki%20Images/InsertingTestScript4.png)

 Now we can get rid of all those errors. Right click on the LiteTest.cs and select exclude from project. Now the only error is that we don't return a value with the TutorialDemoTestCase. This can be fixed by typing "return true;" under your test script. We will go over what this means and how this works with tests later. Now we can run the test, but, as it is, it will produce an error. This error isn't from the code but actually the test itself. What will happen is that the webdriver will type in "Selenium" and <b>instantly</b> look for the link. This produces an error because the link isn't there for another few nanoseconds. To resolve this we need two lines of code:

var wait = new WebDriverWait(driver, TimeSpan.FromMinutes(1));

wait.Until(ExpectedConditions.ElementExists(By.LinkText("Selenium - Web Browser Automation")));

The first line line sets up a wait variable that enables the webdriver to wait for a specific command for up to a minute. The second line will actually utilize the wait variable to wait for the link to appear before executing the next command. The code should now look like this:

//Insert your test script here
<br>
var wait = new WebDriverWait(driver, TimeSpan.FromMinutes(1));
<br>
driver.Navigate().GoToUrl(baseURL + "/");
<br>
driver.FindElement(By.Id("gbqfq")).Clear();
<br>
driver.FindElement(By.Id("gbqfq")).SendKeys("Selenium");
<br>
wait.Until(ExpectedConditions.ElementExists(By.LinkText("Selenium - Web Browser Automation")));
<br>
driver.FindElement(By.LinkText("Selenium - Web Browser Automation")).Click();
<br>
return true;


![InsertTestScript5](https://raw.github.com/simnova/SharpSauce/master/wiki%20Images/InsertingTestScript5.png)

Now if we run it, the test will run and that brings us back to the end of part 1. This concludes part 2. In part 3 we will look at advanced features of SharpSauce as well as having tests actually verify objectives.

Click [here](https://github.com/simnova/SharpSauce/wiki/Unlocking-SharpSauce's-Full-Potential-%5Bpart-3%5D) to move on to part 3.
<br>
Missed part 1? No problem. Just click [here](https://github.com/simnova/SharpSauce/wiki/Getting-Started-and-Running-Your-First-Test--%5BPart-1%5D).

