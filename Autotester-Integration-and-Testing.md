* [Introduction](#introduction)
* [AutoTester Integration](#autotester-integration)
    * [Running the AutoTester](#running-the-autotester)
    * [Integration between SPA and AutoTester](#integration-between-spa-and-autotester)
* [Unit/Integration Testing](#unitintegration-testing)
* [Query Timing Histogram](#query-timing-histogram)

# Introduction

In this section, we will cover the required integration and subsequent testing that you should cover in your Autotester project. We will not cover the platform specific build and install instructions, you may refer to the respective parts - [Windows Visual Studio Startup SPA Solution](Windows-Startup-SPA-Solution) and [Cross-platform Cmake Startup SPA Solution](Cross-platform-Startup-SPA-Solution).

# AutoTester Integration

Your SPA implementation will be tested using an automated tester called Autotester. The AutoTester is implemented in C++11, and it is integrated in your SPA Solution Project. 
The system testing during project evaluation is done using the AutoTester! Hence integrate and use AutoTester as early as possible!

> **Question: Where is the Autotester main function?**
>
> You would not be able to find the main function in SPA Solution Project. You can think of it in this manner - the main function is in the client's code and the implementation is hidden from you. Your code will interface with the autotester via a well-defined API. In short, you should not change the AutoTester source files to add a method main, instead implement the API found in `TestWrapper.h`. See [Integration between SPA and AutoTester](#integration-between-spa-and-autotester) for more details.

## Running the AutoTester

```
<Autotester-binary> <SIMPLE-source> <SIMPLE-queries> <output-xml> -f <query-id>
```

The AutoTester binary accepts three arguments and one optional argument:

1. `<SIMPLE-source>` The file path of the SIMPLE source. This file contains the SIMPLE source code that will be analyzed in test format. 
2. `<SIMPLE-queries>` The file path containing the queries
This file contains the queries that have to be evaluated based on the SIMPLE source code. The file may contain multiple queries, one after another. 
3. `<output-xml>` The file path of the output xml from this run.
4. `-f <query-id>` The specific Query-Id from which the tests will start the run from, referring to the query ids from `<SIMPLE-queries>` file.

The paths are dependent on the platform. After navigating to the location of the autotester, you can run autotester against the Sample source and queries. For example:

* Mac/Linux via CMake: `./autotester ../../../tests/Sample_source.txt ../../../tests/Sample_queries.txt ../../../tests/out.xml`
* Windows via VS: `.\AutoTester.exe ..\Tests\Sample_source.txt ..\Tests\Sample_queries.txt ..\Tests\out.xml`

### Format of SIMPLE queries

The file may contain multiple queries, one after another. Each query is defined using 5 lines, as shown in the following example. The text after → is for illustration and clarity of explaination, and the text should not exist in the queries file.

```
1 - comment                       → Query id and comment
while w;                          → declaration for PQL query
Select w such that Parent(w, 7)   → PQL query 
none                              → expected result of the query
5000                              → time limit (in ms)
```

The query id should be unique, although the autotester will run though if the queries id are not unique.

Here, we shall now discuss the different formats of the returned results:

    Select BOOLEAN ......

For boolean results, the results list contains only one element - "true" or "false", with all characters in lowercase.

    Select a such that ....

For example, if your answer is 9, 7, 1 and 3, then the results list will contain 4 string elements: "9", "7", "1" and "3". Note that you only need to return the statement number(s) if the synonym in the Select clause is of type statement, assign, while or if. If the synonym is of type variable or procedure, return the variable and procedure names respectively. 

If there are no results, just leave the results list empty. Don't add anything to the results list, not even an empty string. The following queries deal with empty results in this manner.

    Select <p, s> such that ...

For tuple results, each result is stored as a string in the results list. However, each component of a result must be separated by one space. For example, if the results are <p, 1>, <q, 4>, then the results list will contain 2 elements: "p 1" and "q 4". Notice that there is only one space between p and 1 as well as q and 4 (_two or more spaces are not allowed_).

    Select s.stmt#... or Select <p.procName, v.varName>...

The format of the results is similar to the previous two cases. For example, if the results to "Select s.stmt#..." are 1 and 6, the results list will contain 2 elements: "1" and "6".

> **How are the results matched?**
>
> The order of the results is not important. The AutoTester will do the sorting of the results for you. The AutoTester will also remove any duplicates it finds in the answers. For example, if you return the answers "1", "3", "3", "2", "3", the AutoTester will consider your answers to be just "1", "2" and "3". Note that when the result is a procedure name or variable name, make sure you do not change the casing. For example, if the result is procedure First, it should be returned as "First", not "first" or "FIRST" or "FiRSt" etc.

#### Proper treatment of empty results

All teams will need to deal with empty results correctly.
There are 2 places where one needs to deal with empty results, namely:

1. The `queries.txt` file that lists the system test cases for the particular source code.
2. Returning results PQL Evaluator to the Autotester, within your implementation. See below for more discussion.

Firstly, there are differences as to how the empty results are dealt with, for example in the `queries.txt` file,
```
1 - Impossible situation
stmt s;
Select s such that Follows*(s, s)
none
10000
```

The recommended format is to refer explicitly as `none` for no results. You can also refer to no results as a blank line, we will use these 2 formats interchangeably.

```
1 - Impossible situation
stmt s;
Select s such that Follows*(s, s)

10000
```

Secondly, when one implements `virtual void evaluate(std::string query, std::list<std::string>& results);` of `TestWrapper`, you must not insert any element into `std::list<std::string>& results`. Do not populate the list results with any values, not even the keyword `none`. ie. `results.size() == 0` must be true if there are no results.

### Output XML

![Output XML](images/fig19.png)

The AutoTester will compare the results returned by your SPA with the expected results shown in the file and decide if the query passed (total match) or failed (results are not matched). Once the testing is completed an xml file is generated, you can view the results of the testing by opening `out.xml` using a browser (shown above).

The XML would need the XML style file `analysis.xsl` to be in the same folder to be displayed correctly using the browser. You may find `analysis.xsl` in the tests folder.

> **Recommended browser - Firefox**
> 
> Remember to visit `about:config` in the location (address) bar and change the preference `privacy.file_unique_origin` to false. Note that you only need to do this once.

## Integration between SPA and AutoTester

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

First, in the header file `TestWrapper.h`, include any other header files necessary for compiling the TestWrapper class. If you need to use instance variables in your implementation, create a private section in the class specification and declare your instance variables there. Next, you need to implement the 3 methods specified in `TestWrapper.h` by writing code for the methods in `TestWrapper.cpp`:

1. The first method is the default constructor `TestWrapper()`, you can create objects that you will need later on for parsing and query evaluation. You can also do any initialization your need for your SPA here. Remember to also implement the destructor `~TestWrapper()`.
2. For the method `virtual void parse(std::string filename);`, the AutoTester will pass the name of the SIMPLE source file through parameter "filename" of this method. What you need to do here is to write code that will invoke the parser/design extractor of your SPA to create the PKB components from the source file.
3. For the method `virtual void evaluate(std::string query, std::list<std::string>& results);`, it has 2 parameters: query will contain the query string while results will store the answers to the query. Here, you will write code that will invoke your SPA to evaluate the query. The answers to the query will be subsequently stored in the results list.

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

# Unit/Integration Testing

Unit and Integration Testing in handled differently on Visual Studio and CMake, using different testing frameworks. You can read more in the links below.

1. Windows Visual Studio Startup SPA Solution - [Visual Studio Testing Framework](https://docs.microsoft.com/en-us/visualstudio/test/writing-unit-tests-for-c-cpp?view=vs-2019#basic-test-workflow)
2. Cross-platform Cmake Startup SPA Solution - [Catch2](https://github.com/catchorg/Catch2/blob/devel/docs/tutorial.md) 


We have included some code stubs to start you off; screenshots are shown below for both project types. Fill in the test cases as needed for Unit Testing and Integration Testing.

![Output XML](images/fig20.png)

![Output XML](images/fig21.png)

# Query Timing Histogram

> This section is under construction and subject to changes.

This section would describe the technicalities used to plot the query timings histogram.
Query timings would be taken into consideration for grading only when the SPA achieves full correctness.
The discussion below is on the average query timing across all queries and it will be used primarily for grading.
However, we can use the histogram curves to distinguish teams that are close.
In the case where the strategy cannot be applied (ie. MacOS cannot be built on Windows), we will use our discretion (ie. use the adjusted MacOS timings) to maintain fairness as much as possible.

We understand that different platform has different performance characteristics due to the differences in OS system calls and different compiler. Considering that, we will be using the following strategy to compare between teams:

* All teams in each target platform would be consistently run on the same hardware with the same compiler/linker etc.
* All teams that have chosen Windows to be their target platform would be considered the common platform for comparison. Windows is chosen as the platform for comparison as the majority of the teams' target platform is Windows. Timings on other platforms would be converted to a Windows equivalent timing as a point in the comparison. Here, we define some useful metrics to enable non-Windows timings to be adjusted. The average time difference between Windows and Mac timings is given below and will only be used to adjust other teams' timings.

    <img src="https://latex.codecogs.com/gif.latex?\overline{delta_M} = \frac{1}{||\mathbb{W}||}\sum_{\forall i \in \mathbb{W}}(timing_W^{(i)} - timing_M^{(i)})" />, 

    <img src="https://latex.codecogs.com/gif.latex?\overline{delta_L} = \frac{1}{||\mathbb{W}||}\sum_{\forall i \in \mathbb{W}}(timing_W^{(i)} - timing_L^{(i)})" />,

    where <img src="https://latex.codecogs.com/gif.latex?timing_W^{(i)}" /> is the i-th SPA project timings on windows (project's target is Windows), 

    <img src="https://latex.codecogs.com/gif.latex?timing_M^{(i)}" /> is the same i-th SPA project but run on MacOS, 

    <img src="https://latex.codecogs.com/gif.latex?timing_L^{(i)}" /> is the same i-th SPA project but run on Linux. 

    <img src="https://latex.codecogs.com/gif.latex?\mathbb{W}" /> is the set of SPA project which has Windows as its target platform.

* All teams that have chosen MacOS to be their target platform would be built and run on both MacOS and on Windows. We will convert the MacOS timings to their Windows equivalents using the <img src="https://latex.codecogs.com/gif.latex?delta_M" /> computed previously. We will also compile and run the SPA project in Windows directly and take the minimum of the 2 timings - Windows equivalent timing converted from MacOS timing and Windows timing of the MacOS project, to be the finalized timing:

    <img src="https://latex.codecogs.com/gif.latex?\min{(timing_M + delta_M, timing_W)}" />, 

* All teams that have chosen Linux would be processed in the same manner as the Mac teams, where instead of MacOS we will run on Linux and use the <img src="https://latex.codecogs.com/gif.latex?delta_L" /> instead.

* Teams should not adjust the optimization flags and keep the configuration that was given. Optimization should be done through design. 