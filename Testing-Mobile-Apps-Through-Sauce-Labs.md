SharpSauce has the capability to run native mobile apps through Appium and Sauce Labs. What this means is that if you have a mobile application that needs to be tested, you can test it using SharpSauce.

<h2>Uploading Your Application to Sauce Labs</h2>
Before you can test your application using SharpSauce, you must do a few things:
<ol>
<li>You should build your mobile application so that it exists in a handy .apk file.</li>
<li>Next, you are going to want to store that .apk file  in a .zip file. You can do this by right-clicking the file, then selecting archive(On windows). Alternatively you can use the command prompt:</li>
</ol>
`zip -r myApplication.zip myApplication.apk`
<ol start=3>
<li>Now you need to make sure that you have cURL installed on your machine. To do so, go to the cURL <a href=http://curl.haxx.se>website</a>. Click the link that looks like "<u>curl and libcurl x.yy.0</u>". The "x.yy.0" will be the version number such as 7.35.0. Make sure you click the link for the highest version. This should take you to a page of archived versions of cURL. Click on the link that says: "curl Download Wizard". Then click on the link that says "curl executable". Now follow the instructions to get the proper download. For "flavour", you will likely want to choose "generic". For the OS Version, select your operating system. If your OS is not listed, then choose "unspecified". You should now be able to download a version of cURL with SSL either enabled or disabled. After you download the version you want, copy it into your C:\Windows folder.</li>
<li>We can finally upload the .apk file to Sauce Labs. To do this, open a command prompt with admin rights and navigate to the folder where your "myApplication.zip" file is stored. Then, enter the following command to upload it to sauce labs. Change Sauce-User and Sauce-Key to your Sauce Labs username and access key, respectively</li> 
</ol>
```curl -u Sauce-User:Sauce-Key -X POST "http://saucelabs.com/rest/v1/storage/Sauce-User/myApplication.zip?overwrite=true" -H "Content-Type: application/octet-stream" --data-binary @myApplication.zip```
<br>
<ol type=a>
<li>You should get a JSON response in the  form of something like this: </li>
</ol>
```{“username”: “Sauce-User”, “size”: 99999, “md5″: “bc01aad123456789glhf9ee6e8c7eab3″, “filename”: “myApplication.zip”}```
<ol type=a start=2>
<li>If you don't get any type of response, your may be running into problems from your workplace's internal network. To side-step this issue, you will need to use a web proxy service. I would recommend using <a href=http://www.telerik.com/fiddler>fiddler</a>. Using fiddler changes the upload command like so: </li>
</ol>
```curl -u Sauce-User:Sauce-Key -X POST "http://saucelabs.com/rest/v1/storage/Sauce-User/myApplication.zip?overwrite=true" -H "Content-Type: application/octet-stream" --data-binary @myApplication.zip -x localhost:portNumber --proxy-user Domain\username:password```

<ol type=a start=3>
<li> you will have to find the portnumber fiddler listens to in tools -> fiddler options -> connections. Your username and password should be your username and password that you use to log into your work domain.</li>
</ol>
<br>
Now you should be ready to use SharpSauce to test your mobile application.

<h2>Testing Mobile Apps Using SharpSauce</h2>
Unfortunately, SharpSauce's mobile application testing functionality is currently undergoing refinement. It is not available on this repository. Yet. This page will be updated when it is has been pushed to the repository.
<br>
For documentation's sake, I would like to document the Desired Capabilities variables used in the mobile test example:
<br>
<ol>
<li>
<b>_App_Package</b>: This capability should be set to the package name of the application. The package name can be found in the AndroidManifest.xml file of the application. "package = 'package name'"</li>
<li><b>_Device</b>: This is what kind of emulator sauce labs will be running. It is incredibly important that this variable is correct. The variable will change depending on whether the app is native or hybrid.
<br>
Native apps are apps that are written to work on one operating system, whether it is ios or android. Hybrid apps are apps that utilize webview so that they can be ported over easily to multiple platforms running different operating systems. 
<br>
If your app is written to be native ios then the _Device variable will be "iphone simulator". If it is native android the _Device variable will be "android". For a hybrid android app, the _Device variable should be "Selendroid". I'm not sure if a hybrid ios app needs a different value.I would assume that it does gven the "droid" part of "selendroid".</li>
<li><b>_App_activity</b>: This is the name of the activity that is launched when the application starts. Typically it is under the app package. This value should start with a "."</li>
<li><b>_Version</b>: This variable is actually more for the tester, since the actual version is taken from the text file that is read. In any case, this should be the version number of the operating system you plan to test on.</li>
<li><b>_DeviceType</b>: This is to let sauce labs know whether to emulate a phone or a tablet for the test.</li>
<li><b>_App</b>: This is where sauce labs can expect to find your application (in .zip form). If you followed the directions above, and successfully uploaded the file to sauce labs, the value should be something like:
<br>
"sauce-storage:myApplication.zip" Note that the "sauce-storage:" part is mandatory (if you uploaded the application to sauce labs as described in the steps above). Also note that this only works if the account that was used to upload the file is the same as the one testing the application. </li>
</ol>
<br>
There does exist an example of a mobile test. Given that the app uses cordova phonegap, I'm not entirely sure how well the example test script would work on a native app. However, for a hybrid app using webview, the example works pretty well. In fact there is pretty much no real difference than writing a script for a webview app than for a web-based application. The only real difference is switching the driver window to webview at the beginning of the test. It appears that all SharpSauce methods apply to webview apps including the wait methods.
<br>
A final thing to keep in mind is that sauce-storage is temporary. It only holds uploaded files for 24 hours, so you may have to re-upload your application if you plan to continue testing it days after you upload.
