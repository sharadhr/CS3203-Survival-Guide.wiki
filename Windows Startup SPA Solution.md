* [Introduction](#introduction)
* 1\. [Getting Started: Installing the Tools](#1-getting-started-installing-the-tools)
    * [1.1. Installing Visual Studio 2019](#11-installing-visual-studio-2019)
    * [1.2. Installing QT Framework](#12-installing-qt-framework) 
* 2\. [Visual Studio 2019 StartupSPASolution](#2-visual-studio-2019-startupspasolution)
    * 2.1. [Content of StartupSPASolution](#21-content-of-startupspasolution)
    * 2.2. [Running the projects in StartupSPASolution](#22-running-the-projects-in-startupspasolution)
    * 2.3. [Potential problems](#23-potential-problems)
* 3\. [AutoTester Integration and Documentation](#3-autotester-integration-and-documentation)
    * 3.1. [Compiling and running the AutoTester](#31-compiling-and-running-the-autotester)
    * 3.2. [Integration between SPA and AutoTester](#32-integration-between-spa-and-autotester)

# Introduction

The Windows Startup SPA Solution offers a starting point for your project development and testing. You may use this sample Visual Studio 2019 (VS2019) solution as a starting point for your project that can be modified according to your need.

In CS32303 we offer two alternatives for your project development:

1. The easiest: use Visual Studio 2019 as your IDE to develop in C++ under Windows. 
2. The not-so-easy: use cmake to develop in C++ cross-platform

Please note that there is **no difference in grading** when choosing one of the two alternatives, as long as your README states clearly if we are to use a Windows machine or a MacOS/Linux machine for your final testing. The compilation and running process should be flawless no matter which alternative you choose. 

**This documentation is applicable to development in VS2019 on Windows!**

The files provided contain the AutoTester libraries needed and used for final testing in CS3203. Please make sure that you read the documentation about the AutoTester to be able to integrate your code with the AutoTester.

<!-- TODO: change links with repository change -->

Download [WIN_StartupSPASolution.zip](https://github.com/AnuKritiW/CS3203-wiki/tree/master/WIN_StartupSPASolution) and unzip it to your local directory. The archive contains:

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

If you plan to use the simple GUI we provide to help you system-test your SPA as early as possible in an user-friendly way, you should install QT **before** coming to the Tools lab. Note that the usage of the use of the GUI is not mandatory for your final SPA testing. You can modify these GUI according to your need. Well-designed and highly functional GUIs might receive bonus marks. 

<!-- TODO: mirrors link not working... check this -->
* Download QT 5.11.1 from one of the [mirrors](https://download.qt.io/archive/qt/5.11/5.11.1/) or from the following [Google drive folder](https://drive.google.com/drive/folders/1FOkwrlMv4fiSx2Z_CbJFnfgmlVJS3wpT?usp=sharing) which may be faster to download.
* During the installation of QT, please ensure that MSVC 2015 32-bit is checked. Although we are using Visual Studio 2019, binaries built for Visual Studio 2015 are compatible with it. 
* Install QT Visual Studio Tools. QT Visual Studio Tools can be installed by **Extensions -> Manage Extensions -> Online** and searching for Qt Visual Studio Tools. The version used is **2.4.3**.

These are required to effectively work with QT as it automates such things as automoccing (generate additional C++ code for QObject system, more details [here](http://doc.qt.io/archives/qt-4.8/moc.html) or code generation for UI forms and selecting QT dependencies without fiddling with Visual Studio property pages.

* Set the QT dependencies in VS by navigating to Extensions -> QT VS Tools → QT Options -> Add. 

Paste the file path of the QT binaries C:\Qt\Qt5.11.1\5.11.1\msvc2015 or using the file browsing functionality, navigate to your QT folder installation.

* Add QT folder installation (C:\Qt\Qt5.11.1\5.11.1\msvc2015\bin) to %PATH% environment variable via System Properties->Environment Variables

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

<!-- TODO: AutoTester link not working... check this -->
Follow the comments in StartupSPASolution\AutoTester\source\TestWrapper.cpp and the instructions given for [AutoTester](https://docs.google.com/document/d/1rHOVYE-doWU20iI_IE8m-tJKGEZdGO46g2pMG3OVRbs/edit#heading=h.rkuk2c6gd6st) to fill in this file with the calls to your SPA (SPA.lib).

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

# 3. AutoTester Integration and Documentation

Your SPA implementation will be tested using an automated tester called Autotester. The AutoTester is implemented in C++11, and it is integrated in the VS StartupSPASolution. 

The system testing during project evaluation is done using the AutoTester! Hence integrate and use AutoTester as early as possible!

## 3.1. Compiling and running the AutoTester

To build (compile + link) your AutoTester, right click the project AutoTester in your StartupSPASolution and choose Build. 

Important: The 'main' method is located in the AutoTester library (which is already linked in the Autotester project). Therefore, you should not change the AutoTester source files to add a method main. 

<!-- TODO: 'earlier' link not working... check this -->
To run the AutoTester from a command prompt (as explained [earlier](https://docs.google.com/document/d/1rHOVYE-doWU20iI_IE8m-tJKGEZdGO46g2pMG3OVRbs/edit#heading=h.knqm4c1f5lsk)), navigate to the executable file and input: 

> AutoTester ..\Tests\Sample_source.txt ..\Tests\Sample_queries.txt ..\Tests\out.xml

If you run the AutoTester generated from the Visual Studio solution, you will find Sample_source.txt and Sample_queries.txt under Tests folder.

The AutoTester accepts three arguments:

* The name of the file containing the SIMPLE source

This file contains the SIMPLE source code that will be analyzed in test format. 

* The name of the file containing the queries

This file contains the queries that have to be evaluated based on the SIMPLE source code. The file may contain multiple queries, one after another. Each query is defined using 5 lines, as shown in the following example:

1 - comment → Query id and comment

while w; → declaration for PQL query

Select w such that Parent(w, 7) → PQL query 

None → expected result of the query

5000 → time limit (in ms) 

Note that the AutoTester will compare the results returned by your SPA with the expected results shown in the file and decide if the query passed (total match) or failed (results are not matched). 

* The output file to store the results of the testing

You may find a few sample input files in “Tests” folder under “StartupSPASolution” folder.

Alternatively, you may run AutoTester with additional arguments:

> AutoTester ..\Tests\Sample_source.txt ..\Tests\Sample_queries.txt ..\Tests\out.xml -f Query-Id

'-f Query-Id' runs AutoTester from a specific Query-Id onwards from the queries file ('Sample_queries.txt')

> AutoTester ..\Tests\Sample_source.txt ..\Tests\Sample_queries.txt ..\Tests\out.xml -n Query-Id -t Time-Allowed

'-n Query-Id -t Time-Allowed' runs AutoTester for a specific Query-Id in the queries file ('Sample_queries.txt'). The query evaluation is stopped after 'Time-Allowed' miliseconds

Once the testing is completed, you can view the results of the testing by opening out.xml using **Mozilla Firefox** (see below for troubleshooting notes).

Notes: 

* Remember to visit about:config in the location (address) bar and change the preference "privacy.file_unique_origin" to false. (You only need to do this once.)
* Make sure that analysis.xsl file is located in the same folder with your xml output file. You may find “analysis.xsl” in the “Tests” folder under “StartupSPASolution” folder.

## 3.2. Integration between SPA and AutoTester

To call your SPA code from AutoTester, you only need to implement the TestWrapper class (already located in the AutoTester project). The following is the source of TestWrapper.h:

```
#ifndef TESTWRAPPER_H
#define TESTWRAPPER_H
#include <string>
#include <iostream>
#include <list>

// include your other headers here
#include "AbstractWrapper.h"

class TestWrapper : public AbstractWrapper {

 public:
  // default constructor
  TestWrapper();
  // destructor
  ~TestWrapper();

  // method for parsing the SIMPLE source
  virtual void parse(std::string filename);

  // method for evaluating a query
  virtual void evaluate(std::string query, std::list<std::string>& results);

};
#endif
```

First, in the header file (TestWrapper.h), include any other header files necessary for compiling the TestWrapper class. If you need to use instance variables in your implementation, create a private section in the class specification and declare your instance variables there. Next, you need to implement the 3 methods specified in TestWrapper.h by writing code for the methods in TestWrapper.cpp.

The first method is the default constructor. In this method, you can create objects that you will need later on for parsing and query evaluation. You can also do any initialization your need for your SPA here. 

The second method is called parse. The AutoTester will pass the name of the SIMPLE source file through parameter "filename" of this method. What you need to do here is to write code that will invoke the parser/design extractor of your SPA to create the PKB components from the source file.

The third method is called evaluate. It has 2 parameters: query will contain the query string while results will store the answers to the query. Here, you will write code that will invoke your SPA to evaluate the query. The answers to the query will be subsequently stored in the results list.

The PQL query comes in the form of a single line (even though it is given as two lines in the test case file - those two lines are concatenated by the AutoTester with a space in the middle). For example, "assign a; stmt s; Select <a, s> such that Parent(s, a)". There are only spaces between the declarations and the query (not a newline). On the other hand, answers to the query must be stored as std::strings in the results list. For example, if the answer to the query is 1 2, 1 5 and 1 8, results will contain 3 elements: "1 2", "1 5" and "1 8". We shall now discuss the different formats of the returned results:

    a. Select BOOLEAN ......

For boolean results, the results list contains only one element - "true" or "false", with all characters in lowercase.

    a. Select a such that ....

For example, if your answer is 9, 7, 1 and 3, then the results list will contain 4 string elements: "9", "7", "1" and "3". Note that you only need to return the statement number(s) if the synonym in the Select clause is of type statement, assign, while or if. If the synonym is of type variable or procedure, return the variable and procedure names respectively.

    a. Select <p, s> such that ...

For tuple results, each result is stored as a string in the results list. However, each component of a result must be separated by one space. For example, if the results are <p, 1>, <q, 4>, then the results list will contain 2 elements: "p 1" and "q 4". Notice that there is only one space between p and 1 as well as q and 4 (two or more spaces are not allowed).

    a. Select s.stmt#... or Select <p.procName, v.varName>...

The format of the results is similar to the previous two cases. For example, if the results to "Select s.stmt#..." are 1 and 6, the results list will contain 2 elements: "1" and "6".

    a. If there are no results, just leave the results list empty. Don't add anything to the results list, not even an empty string.

Important: The order of the results is not important. The AutoTester will do the sorting of the results for you. The AutoTester will also remove any duplicates it finds in the answers. For example, if you return the answers "1", "3", "3", "2", "3", the AutoTester will consider your answers to be just "1", "2" and "3". Note also that when the result is a procedure name or variable name, make sure you do not change the casing. For example, if the result is procedure First, it should be returned as "First", not "first" or "FIRST" or "FiRSt" etc.

The AutoTester works in a cooperative mode. In other words, instead of forcing your program to stop whenever the time limit is reached during the evaluation of a query, it will first signal to your program to stop. Then, it waits for a couple of seconds for your program to do any clean up e.g. deallocating memory. If your program returns within the extended time limit, the AutoTester will continue with the next query. Otherwise, it will print out a message to inform us that the program has refused to terminate, in which case we will forcefully terminate the whole testing and give a full penalty for that query. To do the checking of the stop signal, you need to add some code into your own SPA program as sketched out in the following pseudocode:

```
#include "AbstractWrapper.h"
.....
for each query_clause in query do
  evaluator.eval(query_clause)
  if (AbstractWrapper::GlobalStop) {
    // do cleanup 
    ....
    return
          }
.....
```

However, in many instances it is impossible to catch and implement the GlobalStop, so no penalty is applied if you do not implement it. 