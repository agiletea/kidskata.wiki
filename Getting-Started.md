Each Kata should have its own 'Getting Started' section but, for most coding challenges, you will need to download Visual Studio Code (VSCode) - a free coding editor and [compiler](Glossary#compiler). You will also need to download the tools specific to your coding language. These are often known as Software Development kits (SDK). 

You can download the latest version of VSCode direct from microsoft:

<a href="https://code.visualstudio.com/download" target="_blank">https://code.visualstudio.com/download</a>

If you are using a Windows 10 machine, then you will most likely need the 64 bit version (the 32 bit version is for older machines that do not have a lot of memory)
![Visual Studio Code Download Page](https://user-images.githubusercontent.com/28705512/71558028-7eb3a080-2a46-11ea-8e75-216180b35424.png)

Save the download and then run the VSCodeUserSetup exe. 

You will also need the appropriate toolkit to build your chosen language. For CSharp, this is will be the [Dotnet Code SDK](https://dotnet.microsoft.com/download).

For Windows 64-bit, download from [here](https://dotnet.microsoft.com/download/dotnet-core/thank-you/sdk-3.1.100-windows-x64-installer)

Once you have installed the above prerequisites, head over to your chosen Kata to download its starter project. For this example, we'll use the FizzBuzz kata.

For Windows, download from [here](https://github.com/agiletea/kidskata/archive/v1.0.zip)

For Mac/Linux, download from [here](https://github.com/agiletea/kidskata/archive/v1.0.tar.gz)

Unzip/ unpack the downloaded file and you should find a folder called kidskata-1.0. Open VS Code and click on the **'Open folder..'** link

![VSCode-Open-Folder](https://user-images.githubusercontent.com/28705512/71558300-727d1280-2a49-11ea-9102-847011b4b6f3.png)

Navigate to where you unpacked your download, e.g. C:\Users\ben\downloads\kidskata-1.0. Keep going until you have found a folder called **FizzBuzz*, then click **Select Folder**

If you've found the right place, you should see the FizzBuzz folder view looks similar to the picture below:

![FizzBuzz-Folder-View](https://user-images.githubusercontent.com/28705512/71558333-f33c0e80-2a49-11ea-9c50-3fb82a197669.png)

Visual Studio Code is a great tool that can be used for lots of different coding language. However, before you can use it on a project, you have to install the debugger for the language of your project if it's not already installed (none are installed to start with).

To do this, click on the **Debug** menu and select **install Additional Debuggers** from the dropdown. A list of available debugger extensions should appear in a window on the left hand side. You want to install the **C#** option:

![VS-Code-Install-Debugger](https://user-images.githubusercontent.com/28705512/71558480-c8eb5080-2a4b-11ea-95d0-797056ebd753.png)

This will install the necessary debugger. You will need to restart VS Code when it prompts you. On restart you should be still inside the FizzBuzz folder. You can now try to run the program to check you have all the pre-requisites installed. Hit **F5** and wait for the program to compile and run. If successful, you should see a console window pop up with as below - inviting you ton input a start number, then an end number:

![VSCode-FizzBuzz-Console-Output](https://user-images.githubusercontent.com/28705512/71558600-22a04a80-2a4d-11ea-993c-390213a64b39.png)

Give it a try and you should see the program print out the following:

`Program has completed. Press any key to exit`

Press any key to exit and you are now ready to start your first coding kata!



