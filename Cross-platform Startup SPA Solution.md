* [Introduction](#introduction)
* 1\. [Getting Started: Installing the Tools](#1-getting-started-installing-the-tools)
    * 1.1. [Installing Cmake](#11-installing-cmake)
    * 1.2. [Installing QT Framework](#12-installing-qt-framework) 
* 2\. [Cross-platform Startup SPA Solution](#2-cross-platform-startup-spa-solution)
    * 2.1. [Content of Cross-platform Startup SPA Solution](#21-content-of-cross-platform-startup-spa-solution)
    * 2.2. [Working with cmake in Visual Studio](#22-working-with-cmake-in-visual-studio)
    * 2.3. [Working with cmake in CLion](#23-working-with-cmake-in-clion)
    * 2.4. [Working on macOS using terminal](#24-working-on-macos-using-terminal)
    * 2.5. [Working on Fedora 28 (Linux) using terminal](#25-working-on-fedora-28-linux-using-terminal)
* 3\. [AutoTester Integration and Documentation](#3-autotester-integration-and-documentation)
    * 3.1. [Compiling and running the AutoTester](#31-compiling-and-running-the-autotester)
    * 3.2. [Integration between SPA and AutoTester](#32-integration-between-spa-and-autotester)
* [FAQ](#faq)

# Introduction

The Cross-platform Startup SPA Solution with Cmake offers a starting point for your project development and testing. 

In CS3203 we offer two alternatives for your project development:

1. The easiest: use Visual Studio 2019 as your IDE to develop in C++ under Windows. 
2. The not-so-easy: use cmake to develop in C++ cross-platform

Please note that there is **no difference in grading** when choosing one of the two alternatives, as long as your README states clearly if we are to use a Windows machine or a MacOS/Linux machine for your final testing. The compilation and running process should be flawless no matter which alternative you choose.

**This documentation is applicable to cross-platform development using cmake!**

The files provided contain the AutoTester libraries needed and used for final testing in CS3203. Please make sure that you read the documentation about the AutoTester to be able to integrate your code with the AutoTester.

Download [CP_StartupSPASolution.zip](https://github.com/AnuKritiW/CS3203-wiki/tree/master/CP_StartupSPASolution) and unzip it to your local directory. The archive contains:
* This documentation about 
    * how to install cmake and other tools needed for the project
    * StartupSPASolution for Visual Studio 2019
    * AutoTester 

# 1. Getting Started: Installing the Tools

We are providing students with a cmake version of our starter kit, called “Cross-platform Startup SPA Solution”. This cmake solution can be used as a starting point for your SPA development, testing and AutoTester integration. As an IDE for MacOS, we recommend cross-platform CLion IDE.

NOTES on CLion:

* CLion is not free software. However, it is free for educational use. NUS students can use their u.edu.sg emails to register a license. The process is automated and quick.
* In Windows, debugging is not supported by CLion. However, it's Intellisense maybe better than Visual Studio when you use the Open Folder method.
* On macOS, CLion will require xcode. Please proceed with the installation. See [Section 2.4](#24-working-on-macos-using-terminal) for detail.

Before adopting this Cross-platform Startup SPA Solution, please take note of a few things:

* **All members in the team have to use cmake (even if they develop on Windows, MacOS, or Linux)!** Please do not mix using Windows Startup SPA Solution with using cmake in the same team!
* Some basic knowledge of cmake is required. When working with cmake, you mainly control the building process via editing CMakeLists.txt file as opposed to using the IDE’s GUI to add new files and add dependencies.
* In cmake, we use a unit testing framework called [Catch](https://github.com/catchorg/Catch2). This is because CPPunit for unit testing in Visual Studio is not available in MacOS or Linux.
* **In terms of IDE, members who are using Windows may still use Visual Studio. But those who are on MacOS or Linux need to choose a different IDE since Visual Studio for Mac/Linux does not support C++ by default.**
* **Warning**: We recommend that the entire team uses the same platform and coding environment if possible. While it is possible to develop cross-platform code which works the same on both platform, there are significant differences between the clang/gcc compiler toolchain and msvc toolchain. If the whole team is not developing on the same platform, you might end up spending large amount of time ensuring your code works the same on both platform.

## 1.1. Installing Cmake

Depending on which tools you choose to use for your development, you will need to install Cmake. If you use Visual Studio, cmake is installed during the installation of VS. If you use Clion, you might need to install cmake and configure Clion for using cmake. 

## 1.2. Installing QT Framework 

If you plan to use the simple GUI we provide to help you system-test your SPA as early as possible in an user-friendly way, you should install QT **before** coming to the Tools lab. Note that the usage of the use of the GUI is not mandatory for your final SPA testing. You can modify these GUI according to your need. Well-designed and highly functional GUIs might receive bonus marks. 

* Download QT 5.11.1 from one of the [mirrors](https://download.qt.io/archive/qt/5.11/5.11.1/) or (for Windows only) from the following [Google drive folder](https://drive.google.com/drive/folders/1FOkwrlMv4fiSx2Z_CbJFnfgmlVJS3wpT?usp=sharing) which may be faster to download.
* If you are using QT under Windows (with Cmake), you may want to check Section 1.2 in the [documentation for Windows Startup SPA Solution](https://github.com/AnuKritiW/CS3203-wiki/wiki/Windows-Startup-SPA-Solution).
* Depending on which platform you are on, and the default location you installed QT to, cmake might not be able to find QT by itself. Then you need to change specify qt location at src/autotester_gui/CMakeLists.txt and changing CMAKE_PREFIX_PATH.

**Downloading the packages and installing might take more than one hour!**

# 2. Cross-platform Startup SPA Solution

Our solution is organized by into separate project folders and each contains its own CMakeLists.txt file. The root CMakeLists.txt control which one to build by using add_subdirectory() commands. Additional cmake scripts and utility functions, are to be placed under cmake folder.

## 2.1. Content of Cross-platform Startup SPA Solution

Cross-platform Startup SPA Solution contains five folders (under src):

1. **spa - when compiled, this folder produced a library that is used by all other projects**

    You might wish your headers in dependant libraries' headers to be accessible to those projects which use them. Although there are many ways of achieving this such as include_directories($SOMEPATH) at root CMakeLists.txt, cmake provide a clean way to achieve this via target_include_directories() function. Please refer to src/spa/CMakeLists.txt.

2. **autotester** -  you are linking against autotester.lib and spa.lib. AutoTester contains routines to call the methods you have implemented under SPA. This library is found via cmake script under cmake/FindAutotester.cmake . After find_package(Autotester) is successful, cmake variable  ${AUTOTESTER_LIBRARIES} will be populated which you can then use in target_link_libraries() call to link against. See Section 3 for details on AutoTester. 

3. **unit_testing**  - in this folder, you should add unit tests created for your SPA.

4. **integration_testing**  - in this folder, you should add integration tests created for your SPA (using same unit testing framework as unit_testing). 

    We are using unit testing framework Catch2. This is a header only library which provide macros for writing unit tests. After linking against the library (included under lib folder), unit_testing and integration_testing produce executables which run the unti tests. Since normally, an executable will require a main method to build successfully, we have added an empty `main.cpp` with definition `#define CATCH_CONFIG_MAIN`. This tells catch2 to generate a main method in that file. Please ensure there's only one file with that definition.

    If you are using CLion, it has built in support for Catch framework. To run the tests specified in the project: 
    - Run->Edit Configurations->click the `+` sign at the top left corner and select catch test.
    - Give it a name (unit tests) and choose the unit_testing in the target.
    - When you run, CLion will provide a gui for test report.

5. **autotester_gui** project subdirectory is initially commented out. To work on it you need to uncomment the line add_subdirectory(src/autotester_gui). The integration of the GUI with your SPA code is done in a similar fashion with the AutoTester integration. You will need to edit GUIWrapper to call your SPA code. 

We provide a simple GUI which is able to:
* load SIMPLE source files
* specify input query and
* display the result in a textbox

## 2.2. Working with cmake in Visual Studio

There are two ways to work with cmake in Visual Studio:

* RECOMMENDED: Open Folder mode: use cmake with Visual Studio without using .sln solution files. This feature is called Open Folder and is [introduced](https://blogs.msdn.microsoft.com/vcblog/2016/10/05/bring-your-c-codebase-to-visual-studio-with-open-folder/) in Visual Studio 2019. Visual studio 2019 already comes with cmake bundled and it seamlessly work with this method of opening projects. To use this feature:
    * File->Open->Folder->(navigate to the folder with CMakeLists.txt)
    * After this Visual Studio will automatically generate the cmake cache and it will automatically detect targets specified in CMakeLists.
    * Internally, Visual Studio uses ninja build system(which is configurable via CMakeSettings.json) to build the final binaries. You can control this process(such as where cmakecache folder is) via CMakeSettings.json and .vs folder. Project specific settings such as arguments to pass during debugging is stored in .vs/launch.vs.json. Our CMakeSettings.json configures a 32 bit build and the location of built binaries.
* NOT RECOMMENDED: .sln mode where you generate Visual Studio .sln file from cmake and you open the .sln file normally. When you are making changes such as adding files or reorganizing code folder structure, you are advised not to rely on the Visual Studio and instead edit the CMakeLists.txt files and regenerated the .sln files.

Once the folder is open, debugging works the same as Visual Studio .sln files. Just putting a breakpoint on the line you want to break and in debug mode it will pause at that line accordingly. No special configuration is required.

## 2.3. Working with cmake in CLion

To open a project:

* File->Open->Folder->(navigate to the folder with CMakeLists.txt)
* CLion will then proceed to generate cmake cache after which you can build the project.(Ctrl+F9).

Note that if you are on Windows, debugging is not supported by CLion. However, it's Intellisense maybe better than Visual Studio when you use the Open Folder method.

On macOS, CLion will require xcode. Please proceed with the installation.

## 2.4. Working on macOS using terminal

If you don't use Clion and you mainly work in terminal,you can follow the instructions below to build the project. Assuming $ROOTPATH equals rootpath of the project we have distributed which contains CMakeLists.txt

* install brew:
    * /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
* brew install cmake llvm
* cd $ROOTPATH
* mkdir build
* cd build
* cmake ..
* make -j4

## 2.5. Working on Fedora 28 (Linux) using terminal

If you are an open source fanatic and manage to convince your whole team to switch to Fedora, the instructions are pretty simple for Fedora 28 using GCC:

1. Install all the dependencies:
# dnf install cmake make gcc-c++
2. Unzip the cmake project into your desired directory.
3. Create a new folder called build:
$ mkdir build
4. Navigate into build:
$ cd build
5. Execute cmake:
$ cmake ..
6. Run make:
$ make
7. Navigate to the tests folder:
$ cd ../tests/
8. Run the autotester in directory test, to check if you have everything setup correctly:
$ ../build/src/autotester/autotester Sample_source.txt Sample_queries.txt out.xml

# 3. AutoTester Integration and Documentation

Your SPA implementation will be tested using an automated tester called Autotester. The AutoTester is implemented in C++11, and it is integrated in the StartupSPASolution. 

The system testing during project evaluation is done using the AutoTester! Hence integrate and use AutoTester as early as possible!

## 3.1. Compiling and running the AutoTester

AutoTester is compiled using Cmake, by linking the autotester libraries and spa libraries.. 

Important: The 'main' method is located in the AutoTester library (which is already linked in the Autotester project). Therefore, you should not change the AutoTester source files to add a method main. 

To run the AutoTester from a command prompt, navigate to the executable file and input: 

> AutoTester ..\Tests\Sample_source.txt ..\Tests\Sample_queries.txt ..\Tests\out.xml

The AutoTester accepts three arguments:

The name of the file containing the SIMPLE source
This file contains the SIMPLE source code that will be analyzed in test format. 

The name of the file containing the queries
This file contains the queries that have to be evaluated based on the SIMPLE source code. The file may contain multiple queries, one after another. Each query is defined using 5 lines, as shown in the following example:

1 - comment → Query id and comment

while w; → declaration for PQL query

Select w such that Parent(w, 7) → PQL query 

None → expected result of the query

5000 → time limit (in ms) 

Note that the AutoTester will compare the results returned by your SPA with the expected results shown in the file and decide if the query passed (total match) or failed (results are not matched). 

* The output file to store the results of the testing

You may find a few sample input files in “tests” folder.

Alternatively, you may run AutoTester with additional arguments:

> AutoTester ..\Tests\Sample_source.txt ..\Tests\Sample_queries.txt ..\Tests\out.xml -f Query-Id

'-f Query-Id' runs AutoTester from a specific Query-Id onwards from the queries file ('Sample_queries.txt')

> AutoTester ..\Tests\Sample_source.txt ..\Tests\Sample_queries.txt ..\Tests\out.xml -n Query-Id -t Time-Allowed

'-n Query-Id -t Time-Allowed' runs AutoTester for a specific Query-Id in the queries file ('Sample_queries.txt'). The query evaluation is stopped after 'Time-Allowed' miliseconds

Once the testing is completed, you can view the results of the testing by opening out.xml using Mozilla Firefox (see below for troubleshooting notes).

Notes: 

* Remember to visit about:config in the location (address) bar and change the preference "privacy.file_unique_origin" to false. (You only need to do this once.)
* Make sure that analysis.xsl file is located in the same folder with your xml output file. You may find “analysis.xsl” in the tests folder.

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

# FAQ

1. When I follow the instructions, I get this error:

```
Beginning to parse Simple Program.
End of parsing Simple Program.
terminate called after throwing an instance of 'std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >'
Aborted (core dumped)
```
What should I do?

    a. Check your program parameters. Make sure the 3 paths that you have input as parameters are valid on your system.

2. My program runs, but the output does not look correct (ie. files are not parsed correctly)

    a. Make sure your text files are using the correct line endings for your platform! See http://www.cs.toronto.edu/~krueger/csc209h/tut/line-endings.html for more information! You can convert line endings using linux utilities like dos2unix or unix2doc . Make sure the line endings are appropriate for your platform!

3. I want to use Ubuntu, but I get errors. 

    a. Note that Ubuntu is not a supported platform, but if you wish to use it for your development, you can try compiling using clang: use `CXX=clang++ CC=clang cmake ..` instead of just `cmake ..`