Welcome to part II of the "Creating a Test From Scratch" series. If you didn't bother to look at part I, then click [here](https://github.com/simnova/SharpSauce/wiki/Creating-a-Test-From-Scratch-I) now! Before it is too late! Also, for the purposes of this tutorial, my baseURL variable will be set to "http://newtours.demoaut.com/". So it will look like: `private const string baseURL = "http://newtours.demoaut.com/";` I would recommend you do the same, so that you can follow along.
<br>
<h2>Let's Build a Test Script</h2>
By now you should have your test configuration variables set, your chosen test template in place, and a blank test script. Now we can begin to populate the test script with a script. The first thing you will want to do is be familiar with how the test script of UnitTest3.cs is structured, because we will use that as a starting point. The first line we will add is the all important wait command. For more information about this lovely little command click here. Now then, we will want to add `var wait = new WebDriverWait(driver, TimeSpan.FromMinutes(1));` as the first line of our test script. Remember, this will allow us to avoid a lot of potential headaches, especially if we are dealing with internet explorer. The second line we will want to add is `driver.Navigate().GotoURL(baseURL + "/");`. Now, as discussed in the opening paragraph, our baseURL should be set mercury tours demo site. This is a great, public site that allows us to use more advance features of SharpSauce like logging in and selecting items from dropdown menus. This line of code is what tells our saucelabsdriver which URL to go to at the start of the test.
<br>
<h2> Using SharpSauce Effectively</h2>
This section is devoted to showing you how SharpSauce methods can be used to make your test scripts clean, easy to read, and efficient. 
<br>
<h3>Logging in</h3>
Looking at the Mercury Tours webpage we can see that there is a username and password text field. The great thing about this public site is that there is a built in account that everyone can use. If you enter "tutorial" as the username and password you will successfully sign into Mercury Tours. Generally, in order to automate logging in, we would need at least five lines of code. However, thanks to the magic of SharpSauce, we only need one line. One line and a little bit of information about the text fields.
<br>
If you type "driver." Visual Studio will create a menu where you can see all the methods and attributes tied to that object. There is a lot of them, but they are in alphabetical order, so if you scroll down to the "L"s you should see three methods: 
<br>
loginByName
<br>
loginByID
<br>
loginByTagAndAttribute