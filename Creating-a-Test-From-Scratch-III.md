In the previous sections(Parts [I](https://github.com/simnova/SharpSauce/wiki/Creating-a-Test-From-Scratch-I) and [II](https://github.com/simnova/SharpSauce/wiki/Creating-a-Test-From-Scratch-II)) of creating a test from scratch, we covered creating test script and populating it with methods like loginByID and ClickRadioButtonByName. Now we will look at a few more methods of SharpSauce, as well as ways to stabilize your code so that it is less likely to run into an error due to performance.

<h2>Checkboxes</h2>
In part 2, we were testing the functionality of the radiobutton and dropdown menu methods found in SharpSauce. Now we would like to do the same thing, except for checkbox elements. Unfortunately, there are no checkboxes to be found on the current page. So you can continue to select dates and click radio buttons, but to use the clickCheckBox methods we will first need to advance to the next two webpages. In order to have your webdriver advance you must have it click on the continue button at the bottom of the page. To do this, simply use:
<br>
`driver.FindElementByName("findFlights").Click();`
<br>
This should make the webdriver click on the button and advance you to the next page. As you can see by the image below, the next page doesn't have anything other than more radio buttons. You can select some, if you want, but it isn't necessary. We need to move on to the next page. To do so, we will use this line of code:
<br>
`driver.FindElementByName("reserveFlights").Click();`
<br>
Now you should see a page that looks similar to the one below. Notice that here we have not one, but two checkboxes available to use the clickCheckBox methods on.
<br>
[IMAAAAAAAAGE]
<br>
As I am sure you have figured out by now, the ClickCheckBox methods are used in the same manner as the ClickRadioButton methods. ClickCheckBoxByName and clickCheckBoxByID both take two parameters, one is the corresponding name or ID of the desired checkbox element, the other is the value of the value attribute. We will start by looking at the first checkbox in the "Billing Address" line.
<br>
In our case, the checkbox doesn't have an ID. This forces us to use clickCheckBoxByName. Using the magnifying glass tool we can look at what the values of the name and value attributes are for the checkbox. This lets us call the clickCheckBoxByName method:
<br>
`driver.clickCheckBoxByName("ticketLess", "checkbox");`
<br>
That line should check the desired checkbox. If it doesn't, check that you didn't misspell any of the parameters. That concludes how to use checkboxes. Next we will look at figuring out how to populate textfields with text.

<h2>Entering Text</h2>
So, we previously entered text into a text field to log in to the Mercury Tours site. However, the method we used was designed specifically for logging in. There is another method designed specifically for just entering text into a text field. Let's say that we wanted to enter our first name into the text field under "First Name: ". Using our handy magnifying glass tool we can find out what its name attribute is and then we can use the driver.EnterValueByName method like so:
<br>
`driver.enterValueByName("passFirst0", "Joe-Bob");`
<br>
This will fill out the "First Name: " text field with the preposterous name, Joe-Bob. We can fill out any of these other text fields the same way.

<h2>Using Wait Methods</h2>
Wait methods are important, because while your code may be logically sound, the webdriver may perform the actions too fast resulting in certain commands triggering errors. An example would be if you went to the Google home page and entered something in the search bar. Google automatically redirects to a new page that searches for what you are searching as you type it. If you tried to use this in your test and look for a specific link that appears when you finish typing, you may run into an error. The webdriver would enter the word nearly instantaneously and then immediately try and search for that link. This could result in an error if Google hasn't caught up with the webdriver and populated the page with links. 
<br>
In this sort of situation, we can see the benefit of wait commands. If we waited for the link to appear, then we wouldn't have to worry about our test failing.