There are times when you may not wish to test your web app in Sauce Labs. It might be because you have confidential data, or you may just not want to waste precious minutes in Sauce Labs. Whatever your reason, SharpSauce can accommodate you. Sharpsauce can create a webdriver and run your tests on your local machine browsers, rather than using Sauce Lab virtual machines. 
<br>
<h2>Setting Up A Local Test</h2>
Setting up a local test is a lot like setting up a Sauce Labs remote test, with a few differences. To set up a local test, you will need to copy the local test template. 
<br>
```
//Local Test Templates
        public IWebDriver LocalTest(string browser)
        {
            IWebDriver driver;
            switch (browser)
            {
                //The chrome driver requires that the driver be initialized with the path to the directory the chromedriver.exe is in
                case "chrome":
                    driver = new ChromeDriver(@"C:\Files\GitHub\SharpSauce\ExampleTestProject");
                    break;
                case "firefox":
                    driver = new FirefoxDriver();
                    break;
                case "ie":
                default:
                    driver = new InternetExplorerDriver();
                    break;

            }
            return driver;
        }
```
Make sure that  you change the filepath of the ChromeDriver to the folder where you have your chromedriver.exe. 
<br>
With that done, you can copy either TestChromelocal, TestFirefoxlocal, or TestIelocal from UnitTest1.cs to your project. These test methods should have only two lines of code in them.
<br>
```
[TestMethod]
        public void TestChromelocal()
        {
            var driver = LocalTest("chrome");
            Assert.IsTrue(RunTutorialDemoTestCase(driver));
        }
```
<br>
The first line tells SharpSauce which browser you would like to run locally. The second line asserts that your test case completed and did not fail. Something to note: You won't be able to use just any test case for local tests. If you look at the declaration for most test cases they use a SauceLabsDriver object as a parameter. These drivers are unique to Sauce Labs only. To run a test case locally, you will have to change "SauceLabsDriver" to "IWebDriver". The good news is that test cases that use scripts imported from selenium should work without any other changes. The bad news is that if you use certain SauceLabsDriver methods, you may have to change your code. Because you must change the object type, SauceLabsDriver specific methods like loginByName and SelectDropDownValueById will not work locally and will cause errors. 
<h2>Running A Local Test</h2>
Running a local test is quite simple. Just build your test (F6) and then right click on the Test[browserName]local test and select "run selected tests". That is it, in a matter of seconds, your chosen browser should open up and run your test.