<h2>Introduction</h2>
By now you may be very familiar with SharpSauce and all it has to offer. If you aren't, then feel free to stop on by the three part [tutorial](https://github.com/simnova/SharpSauce/wiki/Getting-Started-and-Running-Your-First-Test--%5BPart-1%5D). However, you may currently be stuck using the UnitTest.cs files, which you may wish to use as references, or just not use at all. If that is the case, then this is the page you have been looking for.

<h2>Creating a New CS file</h2>
 So how can you create a new file and create a working test from there? Well, you will want to go to your Solution Explorer panel and right click on "ExampleTestProject" (We aren't going to go over creating a new project because that is a much more complicated task.) Select Add -> New Item. You will then have an "Add New Item" dialogue box open. Select the "Class" item and rename it to whatever you want. Then hit the "Add" button.
<br>
<br>
<h2>Filling in the Blank Spaces</h2>
Now the first thing we are going to want to do is add the proper libraries to this file. Otherwise things like Selenium and the SauceLabsDriver won't work. The best way to do this is copy  all the "using ..." lines at the top of UnitTest3.cs and paste them over what was created in the new file. Now we will want to make our class capable of running unit tests. To do this simply change your code to look like the code below. The changes you will need to make are <b>[TestClass]</b> and <b>public</b>:
<br>
```
namespace ExampleTestProject
{
    [TestClass]
    public class ExampleClass
    {
    }
}
```
