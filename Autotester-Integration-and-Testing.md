* [Introduction](#introduction)
* 3\. [AutoTester Integration and Documentation](#autotester-integration-and-documentation)
    * 3.1. [Compiling and running the AutoTester](#compiling-and-running-the-autotester)
    * 3.2. [Integration between SPA and AutoTester](#32-integration-between-spa-and-autotester)
* [FAQ](#faq)


In this section, we will cover the required integration and subsequent testing that you should cover in your Autotester project. 

# AutoTester Integration and Documentation

Your SPA implementation will be tested using an automated tester called Autotester. The AutoTester is implemented in C++11, and it is integrated in the StartupSPASolution. 

The system testing during project evaluation is done using the AutoTester! Hence integrate and use AutoTester as early as possible!

## Compiling and running the AutoTester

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
