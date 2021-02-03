* [Introduction](#introduction)
* 1\. [Getting Started: Installing the Tools](#1-getting-started-installing-the-tools)
    * [1.1. Installing Visual Studio 2019](#11-installing-visual-studio-2019)
    * [1.2. Installing QT Framework](#12-installing-qt-framework) 
* 2\. [Visual Studio 2019 StartupSPASolution](#2-visual-studio-2019-startupspasolution)
    * 2.1. [Content of StartupSPASolution](#21-content-of-startupspasolution)
    * 2.2. [Running the projects in StartupSPASolution](#22-running-the-projects-in-startupspasolution)
    * 2.3. [Potential problems](#23-potential-problems)
* [FAQ](#faq)

# Introduction

The Windows Startup SPA Solution offers a starting point for your project development and testing. You may use this sample Visual Studio 2019 (VS2019) solution as a starting point for your project that can be modified according to your need.

In CS32303 we offer two alternatives for your project development:

1. The easiest: use Visual Studio 2019 as your IDE to develop in C++ under Windows. 
2. The not-so-easy: use cmake to develop in C++ cross-platform

Please note that there is **no difference in grading** when choosing one of the two alternatives, as long as your README states clearly if we are to use a Windows machine or a MacOS/Linux machine for your final testing. The compilation and running process should be flawless no matter which alternative you choose. 

**This documentation is applicable to development in VS2019 on Windows!**

The files provided contain the AutoTester libraries needed and used for final testing in CS3203. Please make sure that you read the documentation about the AutoTester to be able to integrate your code with the AutoTester.

Download [WIN_StartupSPASolution.zip](../tree/main/WIN_StartupSPASolution/WIN_StartupSPASolution.zip) and unzip it to your local directory. The archive contains:

* This documentation about 
    * how to install Visual Studio 2019 and other tools needed for the project
    * StartupSPASolution for Visual Studio 2019
    * AutoTester 
* StartupSPASolution folder containing a sample Visual Studio 2019 solution named StartupSPASolution.sln

# 1. Getting Started: Installing the Tools

## 1.1. Installing Visual Studio 2019

**Before** coming for the Tools lab, you should download and install Visual Studio 2019. 

We recommend you to choose and install Visual Studio 2019 Enterprise Edition. However,  Visual Studio 2019 Community edition should work as well.   

Go to the [Microsoft Azure Education portal](https://portal.azure.com/#blade/Microsoft_Azure_Education/EducationMenuBlade/software) and login with your NUS email account to download the installation file and license key for the Enterprise Edition:

When you start your installation you will be asked to choose what to install. You should choose at least the following packages:

* Desktop Development with C++
* Visual Studio extension development
* Linux development with C++ and .NET cross-platform development tools (only if you plan to use the not-so-easy alternative B based on cmake in your team)

**The installation might take more than one hour!**

## 1.2. Installing QT Framework 

If you plan to use the simple GUI we provide to help you system-test your SPA as early as possible in an user-friendly way, you should install QT **before** coming to the Tools lab. Note that the usage of the use of the GUI is **not mandatory** for your final SPA testing. You can modify these GUI according to your need.

* Download QT 5.14.2 from one of the [mirrors](https://download.qt.io/archive/qt/5.14/5.14.2/)
* During the installation of QT, please ensure that MSVC 2017 32-bit is checked. Although we are using Visual Studio 2019, binaries built for Visual Studio 2015 are compatible with it. 
* Install QT Visual Studio Tools. QT Visual Studio Tools can be installed by **Extensions -> Manage Extensions -> Online** and searching for Qt Visual Studio Tools. The version used is **2.5.2.1**.

These are required to effectively work with QT as it automates such things as automoccing (generate additional C++ code for QObject system, more details [here](http://doc.qt.io/archives/qt-4.8/moc.html) or code generation for UI forms and selecting QT dependencies without fiddling with Visual Studio property pages.

* Set the QT dependencies in VS by navigating to Extensions -> QT VS Tools → QT Options -> Add. 

Paste the file path of the QT binaries C:\Qt\Qt5.14.2\5.14.2\msvc2017 or using the file browsing functionality, navigate to your QT folder installation.

* Add QT folder installation (C:\Qt\Qt5.14.2\5.14.2\msvc2017\bin) to %PATH% environment variable via System Properties->Environment Variables

Ensure that the following is done as well:

* Right-click on Gui project > Qt Project Settings > Qt Modules tab, ensure that the checkbox for Core, GUI and Widgets are checked.

**Downloading the packages and installing might take more than one hour!**

# 2. Visual Studio 2019 StartupSPASolution

This sample solution StartupSPASolution.sln can be used as a start-up framework for your project development and testing. This solution helps you organize code and test-cases and, then, run AutoTester.

Note that in Visual Studio you should choose between two configurations: Debug and Release. The debug configuration allows you to debug your code line by line, watch variable, put breakpoints, etc. The Release configuration does not allow debug functionalities, and generates an optimized output (executable/ library) that runs faster than the Debug version.  Release is used only in the final stages of the development and testing (submission). We present the solution file for the Debug configuration (and the Release configuration should be handled in a similar fashion).

Please note that the platform you should choose for Visual Studio development is Win32 (due to compatibility issues between AutoTester and QT).

## 2.1 Content of StartupSPASolution

StartupSPASolution.sln solution contains five projects:

1. **SPA**: This is a static library project. This project contains the implementation for your SPA. Currently, only a few key headers and CPP files have been created and added to this project. The files belonging to project SPA are located under folder “StartupSPASolution\source”. You can add multiple folders/files with your source code. 

All the other four projects depend on this project. Hence, when building any of the other three projects, this project is automatically built. The output after successfully building this project is a static library, SPA.lib, located under “StartupSPASolution\Debug”.

2. **AutoTester**: This is a Visual C++ Windows Console Application (without precompiled headers). This project integrates your SPA implementation with the AutoTester. Currently, only a few file are needed and added in this project. The files belonging to project AutoTester are located under folder “StartupSPASolution\AutoTester\source”.

Follow the comments in StartupSPASolution\AutoTester\source\TestWrapper.cpp and the instructions given for AutoTester to fill in this file with the calls to your SPA (SPA.lib).

The folder “StartupSPASolution\Tests” contains your SIMPLE code files and query files, in the format specified in the AutoTester documentation.This project depends on SPA project (SPA.lib) and on AutoTester library. The sample already contains the AutoTester libraries (under StartupSPASolution\lib).

The output after successfully building this project is an executable file, AutoTester.exe, located under “StartupSPASolution\Debug”.

3. **UnitTesting**: This is a Visual C++ Native Unit Test project. In this project, you should add unit tests created for your SPA. Currently, only one CPP file has been created and added to this project. The files belonging to project UnitTesting are located under folder “StartupSPASolution\UnitTesting”. 

This project depends on SPA project (SPA.lib) and on Unit Tests headers. The output after successfully building this project is a dynamic library, UnitTesting.dll, located under “StartupSPASolution\Debug”. To run the tests, you need to navigate at Tests→Run

4. **IntegrationTesting**: This is a Visual C++ Native Unit Test project. In this project, you should put integration tests created for your SPA. Currently, only one CPP file has been created and added to this project. The files belonging to project IntegrationTesting are located under folder “StartupSPASolution\IntegrationTesting”. 

This project depends on SPA project (SPA.lib) and on Unit Tests headers. The output after successfully building this project is a dynamic library, IntegrationTesting.dll, located under “StartupSPASolution\Debug”. To run the tests, you need to navigate at Tests→Run

5. **GUI**: This is a Visual C++ Qt Console Application project. This project contains a simple GUi for your SPA. The files belonging to project Gui are located under folder “StartupSPASolution\Gui”. This project depends on SPA project (SPA.lib) and generates an executable under “StartupSPASolution\Debug”.

The GUI project is initially provided in unloaded state. You need to right-click on the project and choose Reload project to enable it. 

The integration of the GUI with your SPA code is done in a similar fashion with the AutoTester integration. You will need to edit GUIWrapper to call your SPA code. 

We provide a simple GUI which is able to:

* load SIMPLE source files
* specify input query and
* display the result in a textbox

## 2.2. Running the projects in StartupSPASolution

To run your projects from Visual Studio, first set your start-up project to either AutoTester or GUI. Note that only these two project can be executed using the Run option from VS (green Run button). UnitTesting and IntegrationTesting have to be run from Tests menu, while SPA is a library without a main function (cannot run).

1. Running the AutoTester from VS requires you to correctly set your command line arguments from AutoTester Project Properties -> Debugging -> Command Arguments. 
2. Running the AutoTester executable from command line is possible by opening a command prompt and typing AutoTest.exe from the Debug folder (where AutoTester.exe is located).
3. Running the GUI from VS should be done by setting the GUI as startup and Run from the menu.
4. Running the GUI executable is possible by double-clicking Gui.exe from the Debug folder.

## 2.3. Potential problems

While the StartupSPASolution solution builds and links successfully , you might have problems in linking your projects and adding dependencies once you start modifying this solution. Here are a few things that you need to check in case you have linking errors (given for Debug configuration, while Release configuration is similar):

* Solution properties: under “Project Dependencies” show the correct chain of dependencies among the projects in your solution.
* Project properties: check the following:

    1. **Configuration Properties/General**: ensure that the “Configuration Type” is either Static Library(.lib for SPA project), Application (.exe for AutoTester projects), or Dynamic Library (.dll for for UnitTesting and IntegrationTesting).
    2. **C/C++/Code Generation**: ensure that the “Runtime Library” is “Multi-threaded Debug (/MDd)”. A linking error appears if this field is not set properly. You will not need to change this setting if you have linked the appropriate library.
    3. **C/C++ General**: ensure that “Additional Include Directories” are correctly filled in. Fill in this field if you use external headers/files that are not defined in the project. Be sure to add the correct path to the external files. A building error appears if this field is not set properly.
    4. **Linker/Input**: ensure that the “Additional Dependencies” contain the correct path and name to your libraries that you use in the project. Be sure to use the appropriate version of AutoTester for the correct build configuration (AutoTester_debug.lib, AutoTester_release.lib appropriately). A linking error (LNK2038) appears if the dependencies are not set correctly. Also, a linking warning regarding debug information might appear when the libraries are not built using Debug information (/MD instead of /MDd see point 2.). You may ignore this warning.
    5. **Linking warning and errors** regarding “machine type 'x64' conflicts with target machine type 'x86'”. This can be caused if you downloaded 64 bit version of QT. The whole solution should use 32-bit target platform settings. In general, you cannot mix 32-bit and 64-bit projects.

* Running the GUI Error messages regarding “Qt5Core.dll was not found....” when you double-click on Gui.exe in Windows Explorer. This is because Windows is unable to the required .dll files for QT. To fix this, add C:\Qt\Qt5.11.1\5.11.1\msvc2015\bin to %PATH% environment variable via System Properties->Environment Variables


# FAQ

1. When I build the project, I get an error about cannot opening the lib file. 
    1. The autotester lib file is missing, download a fresh copy and check your gitignore files.
2. When I run autotester, I get "Could not find pdf. AutoTester.exe was built with /DEBUG:FASTLINK which requires object files for debugging."
    1. Conflicts with the `.vs` directory is causing this. Make sure that `.vs` is ignored properly and not copied across machines.
    2. Avoid using file syncing software like Dropbox or OneDrive and use git.