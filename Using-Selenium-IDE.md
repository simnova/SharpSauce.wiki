In order to properly use the SharpSauce library, you should have some tests ready to run or debug. One of the easiest ways to create an adequate test template of what you want to do is to use Selenium IDE.

First, you must download Selenium IDE. You can find Selenium's download page [here](http://docs.seleniumhq.org/download/). Notice that it is a Firefox plugin, meaning that it won't work in Chrome or Internet Explorer or any other browser. Once you have downloaded and installed Selenium IDE you can open it by clicking the "tools" tab on the Firefox menu and selecting "Selenium IDE". Alternatively, you can press ctrl+alt+S (On Windows machines). This will bring up the Selenium IDE interface.

By default the red "record" button will be enabled, meaning that Selenium IDE will record your interactions in a Firefox browser until you click the record button. Performing any interaction in the browser such as clicking a link or typing something into a search bar and pressing enter will create two commands in Selenium IDE.

Interactions in the browser are translated to commands by Selenium IDE. Each command will have a command and target component. The command component describes the type of action that will be performed. For instance, the first command of every new test should always be "open". "Open" tells Selenium IDE to open a Firefox browser and navigate to a target webpage. The Target component is what the action will be performed on. For instance, if we wished to open up a browser to Google's homepage the command would be "open", and the target would be "/". The reason the target would only be "/" is because we would have to have "http://wwww.google.com" in the Base URL text box. Thus, the command "open /" with a base URL of "http://www.google.com" is the same as "open http://www.google.com/". 

The third component of a command is only used 

