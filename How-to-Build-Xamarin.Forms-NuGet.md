> Check out this updated blog post, [Debugging Xamarin Open Source Frameworks: Part 1 – Xamarin.Forms](https://blog.xamarin.com/debugging-xamarin-forms/)

There are 2 recommended options for building Xamarin.Forms and packaging a NuGet to be distributed within a local organization. 

1. On Windows
2. On Visual Studio Team Services (VSTS)

## On Windows
To build Xamarin.Forms Nuget locally is most easily done on a Windows machine. You'll want to use Visual Studio 2015 if you are including the soon to be deprecated Windows Phone 8 and 8.1, or you can use Visual Studio 2017. 

The build is quite straight forward: 

1. Select Debug or Release
2. Right click the solution and select Build.

A Mac build host is not required.

Once the solution is done building successfully you are ready to package the freshly made assemblies into a NuGet package. To do this, execute [create-nuget.bat](https://github.com/xamarin/Xamarin.Forms/blob/master/create-nuget.bat) to generate the documentation xml for integrated IDE help and output the NuGet.

> Note, this script is set to expect the debug configuration. 

The NuGet package will be in your root directory when it’s complete.

## On Visual Studio Team Services (VSTS)
If you don’t already have a VSTS account, <a href="https://www.visualstudio.com/">sign up to get started for free</a>. Visual Studio Team Services provides a wealth of tasks to create a very flexible build solution, and for our needs it will:
<ul>
 	<li>Get Xamarin.Forms Source</li>
 	<li>Restore NuGet packages</li>
 	<li>Build the solution</li>
 	<li>Generate the documentation</li>
 	<li>Package the NuGet</li>
 	<li>Publish it</li>
</ul>

<img class="aligncenter size-full wp-image-32568" src="https://s3.amazonaws.com/blog.xamarin.com/wp-content/uploads/2017/07/24091314/vsts-projects.png" alt="" width="750" />

First, create or choose a project on VSTS. Click <em>New Project</em> from your VSTS landing page and fill in your preferences. Once created, go to the Build &amp; Release tab for the project. Create a new Build definition.

<h3>Get Xamarin.Form Source</h3>
Start with an <em>Empty process</em>. For the “Default agent queue” select <em>Hosted</em>.

The task <em>Get Sources</em> is provided by default. Choose that task and configure from where you want to pull your Xamarin.Forms code.
<ul>
 	<li>This project</li>
 	<li>Github</li>
 	<li>Remote repo</li>
 	<li>Subversion</li>
</ul>
<img class="aligncenter size-full wp-image-32569" src="https://s3.amazonaws.com/blog.xamarin.com/wp-content/uploads/2017/07/24092022/vsts-get-sources.gif" alt="" width="750" />

### Restore NuGet Packages
As usual, before we can build any solution including Xamarin.Forms, you want to make sure any NuGet dependencies have been restored. Visual Studio kindly does this for you by default when running a build locally.

Click <em>Add Task</em> and add the “NuGet” task. Change to <em>0.*</em> in the Version drop down for the task. This provides the ability to customize NuGet arguments more easily. For the “Path to Solution” enter “Xamarin.Forms.sln” since it’s in the root of the repository.

<img class="aligncenter size-full wp-image-32570" src="https://s3.amazonaws.com/blog.xamarin.com/wp-content/uploads/2017/07/24092723/vsts-add-task.gif" alt="" width="750" />

Make sure the “Installation type” is set to <em>Restore</em>.

Include these arguments:
<pre class="wrap:true lang:sh decode:true ">-source "https://www.nuget.org/api/v2;https://www.myget.org/F/nuget;https://www.myget.org/F/xamarinforms-ci/api/v3/index.json;https://www.myget.org/F/yoga/api/v3/index.json;https://www.myget.org/F/xamprojectci/api/v3/index.json;"</pre>

### Build The Solution
Now we're ready to build the solution. Add another task and this time choose “Visual Studio Build”. Again, point to the “Xamarin.Forms.sln”. Add variables you can change depending on what you want to build in the Platform and Configuration fields.

<strong>Platform:</strong> $(BuildPlatform)<br/>
<strong>Configuration:</strong> $(BuildConfiguration)

When you kick off the build later, these will be options you can set.

Check the <em>Clean</em> box.

### Generate The Documentation
Build all the appropriate xml files needed by the IDEs to display documentation. To do this you’ll need one Batch Script and three Command Line tasks. You've already mastered finding tasks and adding them to the process, so let’s forgo repeating that. Here are the settings for those tasks.

<strong>Batch Script</strong><br/>
<strong>Display Name:</strong> Update XML Documentation<br/>
<strong>Path:</strong> update-docs-windows.bat

<strong>Command Line</strong><br/>
<strong>Display Name:</strong> Generate XML Documentation (Core)<br/>
<strong>Tool:</strong> $(Build.SourcesDirectory)\tools\mdoc\mdoc.exe<br/>
<strong>Arguments:</strong> export-msxdoc -o Xamarin.Forms.Core.xml Xamarin.Forms.Core<br/>
<strong>Working Folder:</strong> docs

<strong>Command Line</strong><br/>
<strong>Display Name:</strong> Generate XML Documentation (XAML)<br/>
<strong>Tool:</strong> $(Build.SourcesDirectory)\tools\mdoc\mdoc.exe<br/>
<strong>Arguments:</strong> export-msxdoc -o Xamarin.Forms.Xaml.xml Xamarin.Forms.Xaml<br/>
<strong>Working Folder:</strong> docs

<strong>Command Line</strong><br/>
<strong>Display Name:</strong> Generate XML Documentation (XAML)<br/>
<strong>Tool:</strong> $(Build.SourcesDirectory)\tools\mdoc\mdoc.exe<br/>
<strong>Arguments:</strong> export-msxdoc -o Xamarin.Forms.Maps.xml Xamarin.Forms.Maps<br/>
<strong>Working Folder:</strong> docs

### Package The NuGet
Finally, the step you’ve been waiting so patiently for! Add a “NuGet Packager” task and configure it.

<strong>Version 0.*</strong><br/>
<strong>Patch to the nuspec:</strong> .nuspec/Xamarin.Forms.nuspec<br/>
<strong>Configuration to Package:</strong> $(BuildConfiguration)<br/>
<strong>Addition build properties:</strong> IdAppend=.Custom

### Publish the NuGet
Perhaps you want to publish to a MyGet feed you control. You can do that here. For simplicity, let’s just put the package in a folder in the VSTS project. Add a task for Publish Build Artifacts.

## Get Building
Save and queue your build. From the Builds tab you can access the build history and see your job’s status, any errors, etc.

<img class="aligncenter size-full wp-image-32567" src="https://s3.amazonaws.com/blog.xamarin.com/wp-content/uploads/2017/07/24085314/vsts-build-running.gif" alt="" width="750" />

Now you’re all set to build Xamarin.Forms and distribute within your own organization! 

If you’re making fixes or customizations that everyone can benefit from, please open a pull request on GitHub and share the love.

> Please do not publish to NuGet as that will create confusion with the official Xamarin.Forms package.

