# Welcome to the NuGetDeploy wiki!

## Visual Studio Integration
The tool adds a two new menu commands which are only available when right clicking on a single project. Furthermore a new option will be available under Tools -> Options -> NuGet Deploy, with a number of sub categories, which are explained further down the description. Below is a screenshot showing the menu command.

![VS Menu Command](http://xyanid.de/projects/nugetdeploy/images/VS%20Menu.png)

## Menu Commands
The Menu commands provide the main functionality of the tool, as said there are two commands. Both will open a new Dialogues, which are explained down below.

### Nuget Deploy...
![test](http://xyanid.de/projects/nugetdeploy/images/Dialog Deploy - NuSpec Metadata.png)

This dialogue is shown when selecting the NuGet deploy..., allowing you to select a msbuild.exe which will be used to build the project as well as the NuGet server on which to deploy the package.

If you have not set a NuGet server or msbuild.exe yet, you can choose the <new...> entry in the combo box, which will prompt you select a msbuild.exe on your system or provide a NuGet Server. Those information will also be stored in the configuration.

As you can see there are three sub pages which provide an overview of the deployment that is about to take place. The option available in those pages are explained in the following section.