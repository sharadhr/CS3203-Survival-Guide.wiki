* [Submission Instructions](#submission-instructions)
* 1\.  [General requirements for SPA prototype](#1-general-requirements-for-spa-prototype)
* 2\. [The scope of prototype implementation](#2-the-scope-of-prototype-implementation)
    * 2.1 [Implement the (almost) full specification of SIMPLE:](#21-implement-the-almost-full-specification-of-simple)
    * 2.2 [PKB contents](#22-pkb-contents)
    * 2.3 [PQL queries and Query Processor for the prototype](#23-pql-queries-and-query-processor-for-the-prototype)
* 3\. [Discover and document abstract APIs for design abstractions](#3-discover-and-document-abstract-apis-for-design-abstractions)
    * 3.1 [Parser → ProcTable, Parser → VarTable](#31-parser--proctable-parser--vartable)
    * 3.2 [Parser → AST](#32-parser--ast)
    * 3.3 [Parser → Follows, Parser → Parent](#33-parser--follows-parser--parent)
    * 3.4 [Query Processor → AST, Query Processor → VarTable](#34-query-processor--ast-query-processor--vartable)
    * 3.5 [Query Processor → Follows](#35-query-processor--follows)
    * 3.6 [Query Processor → Parent](#36-query-processor--parent)
    * 3.7 [Parser → Modifies for assignment statements](#37-parser--modifies-for-assignment-statements)
    * 3.8 [Query Processor → Modifies for assignment statements](#38-query-processor--modifies-for-assignment-statements)
* 4\. [Suggested iteration phases](#4-suggested-iteration-phases)
* 5\. [Testing your prototype](#5-testing-your-prototype)
* 6\. [Bonus points](#6-bonus-points)
* 7\. [A checklist of implementation issues](#7-a-checklist-of-implementation-issues)
    * 7.1 [SPA Source Processor / PKB](#71-spa-front-source-processor--pkb)
    * 7.2 [Query Processor](#72-query-processor)
    * 7.3 [User Interface](#73-user-interface)
* 8\. [Report](#8-report)
* 9\. [Rough marking scheme](#9-rough-marking-scheme)
    * 9.1 [AutoTester Evaluation](#91-autotester-evaluation)
    <!-- * 9.2 [Report](#92-report) -->
    * 9.2 [Additional Notes](#92-additional-notes)
* [Appendix A: Project Report Format](#appendix-a-project-report-format)
    * 1\. [Scope of the prototype implementation](#1-scope-of-the-prototype-implementation)
    * 2\. [Development plan](#2-development-plan)
    * 3\. [SPA design](#3-spa-design)
        * 3.1 [Overview](#31-overview)
        * 3.2 [Design of SPA components](#32-design-of-spa-components)
        * 3.3 [Component interactions](#33-component-interactions)
    * 4\. [Documentation and coding standards](#4-documentation-and-coding-standards)
    * 5\. [Testing](#5-testing)
        * 5.1 [Test plan](#51-test-plan)
        * 5.2 [Examples of test cases of different categories](#52-examples-of-test-cases-of-different-categories)
    * 6\. [Discussion](#6-discussion)
    * 7\. [Documentation of abstract APIs](#7-documentation-of-abstract-apis)
        * 7.1 [VarTable](#71-vartable)
        * 7.2 [ProcTable](#72-proctable)
        * 7.3 [AST](#73-ast)
        * 7.4 [Follows, Follows*](#74-follows-follows)
        * 7.5 [Parent, Parent*](#75-parent-parent)
        * 7.6 [Modifies for assignment statements](#76-modifies-for-assignment-statements)
        * 7.7 [Uses for assignment statements](#77-uses-for-assignment-statements)
* [Appendix B: Guidelines for LumiNUS Submission](#appendix-b-guidelines-for-luminus-submission)
* [Appendix C: Running check-submission.py](#appendix-c-running-check-submissionpy)

# Submission Instructions

*Code & Test Cases Deadline*: **Mon, 22 Feb, 2pm**

**Submission**:

1. **Code**: Create one folder, named **Code\<XX\>**, where \<XX\> is your team number. It should contain a README file and the Visual Studio 2019 Solution with all your code (integrated with Autotester) that we will build, run and test.
2. **Test Cases**: Create one folder, named "Tests\<XX\>", where \<XX\> is your team number. It should contain all your system acceptance test cases for at least **THREE** SIMPLE programs. For each SIMPLE program, the test cases should consist of at least **THREE** queries for each type of query condition (e.g., three for Follows, three for Modifies, three for pattern, etc.) and **TEN** queries for various combinations of query conditions (e.g., two for Follows + pattern, three for Modifies + pattern, etc.).
3. Place the report and the two folders in another folder named **Team\<XX\>**, and archive it in a file named **Team\<XX\>.zip**. Submit the archive to **LumiNUS -> CS3203 -> Files -> Student Submission -> Iteration 1 Code**.
4. Detailed guidelines for LumiNUS submission are given in [**Appendix B**](#appendix-b-guidelines-for-luminus-submission).
5. Each team should submit only **one** copy of the code. For multiple submissions received from the same team, we will mark the most recent one.
6. You are strongly advised to **carefully read all sections** of this document to understand the requirements. When in doubt, contact the teaching team as soon as possible for clarifications.
7. This iteration accounts for 15% of the final grade. See [**Section 9**](#9-rough-marking-scheme) for the rough marking scheme.

**Late Submission Policy:**
* Penalty for **code** submission within 24 hours after the deadline: 15 points (out of 100)
* We will **not** accept your code after **Tue, 23 Feb, 2pm**.

*Report Draft Deadline*: **Wed, 3 Mar, 2pm**

**Submission**:

1. **Report**: Create a PDF file, named **Team\<XX\>.pdf**, where \<XX\> is your team number. (Project report format guidelines are provided in [**Appendix A**](#appendix-a-project-report-format).) The PDF file should include **the team number**, as well as **the full names and matriculation numbers of the team members.**. (We may need to contact you during testing).
2. Submit the archive to **LumiNUS -\> CS3203 -\> Files -\> Student Submission -\> Iteration 1 Report Draft**.
5. Detailed guidelines for LumiNUS submission are given in [**Appendix B**](#appendix-b-guidelines-for-luminus-submission).
6. Each team should submit only **one** copy of the report.

**Late Submission Policy:**
* Penalty for **report** submission within 24 hours after the deadline: 5 points (out of 100)
* We will **not** accept your report after **Wed, 3 Mar, 2pm**.

# 1.  General requirements for SPA prototype

You are to develop an SPA prototype, which is a fully operational mini-SPA. This prototype should allow you to enter a source program (written in SIMPLE) and some queries (written in a subset of PQL). It should parse the source program, build some of the design abstractions in PKB, evaluate the queries and display the query results.

The idea of the prototype is to let you see the main SPA components in simplified form. Your solution should comply with the SPA architecture described in the course materials (i.e., lecture notes and handouts).

Even though some of the functionalities may be quite small, organize your code so that source files and directories clearly correspond to the SPA architecture.

Use naming conventions to make this correspondence visible. In particular, implement SPA components and design abstractions in separate C++ source files and directories. Each of the design abstractions must be implemented in separate source files (.cpp), and its concrete APIs (public interfaces) should be defined in the corresponding header file (.h). All the communications between SPA components and design abstractions should be done via their concrete APIs. Use the same symbolic names for data types in abstract APIs and corresponding implementation classes. ‘typedef’ can easily assign specific C++ data type to symbolic names.

Integrate Autotester with your program. Use Autotester to reuse test cases and automate testing. This will save you a lot of time.

**The above are compulsory requirements for organizing your C/C++ programs for SPA. You are _not_ allowed to use parser generators or additional libraries, such as Bison/Flex/Boost, for parsing SIMPLE source.**

![figure-1](images/fig1.png)

# 2. The scope of prototype implementation

## 2.1 Implement the (almost) full specification of SIMPLE:

**Lexical tokens:**

LETTER  : A-Z | a-z -- capital or small letter

DIGIT   : 0-9

NAME    : LETTER (LETTER | DIGIT)\* -- procedure names and variables are strings of letters, and digits, starting with a letter

INTEGER : DIGIT+ -- constants are sequences of digits

<br/><br/> 

**Grammar rules:**

program: procedure

procedure: ‘procedure’ proc\_name ‘{‘ stmtLst ‘}’

stmtLst: stmt+

<br/><br/> 

stmt: read | print | while | if | assign

read: ‘read’ var\_name;

print: ‘print’ var\_name;

while: ‘while’ ‘(’ cond\_expr ‘)’ ‘{‘ stmtLst ‘}’

if: ‘if’ ‘(’ cond\_expr ‘)’ ‘then’ ‘{‘ stmtLst ‘}’ ‘else’ ‘{‘ stmtLst ‘}’

assign: var\_name ‘=’ expr ‘;’

<br/><br/> 

cond\_expr: rel\_expr | ‘!’ ‘(’ cond\_expr ‘)’ | ‘(’ cond\_expr ‘)’ ‘&&’ ‘(’ cond\_expr ‘)’ |
‘(’ cond\_expr ‘)’ ‘||’ ‘(’ cond\_expr ‘)’

rel\_expr: rel\_factor ‘>’ rel\_factor | rel\_factor ‘>=’ rel\_factor | rel\_factor ‘<’ rel\_factor | rel\_factor ‘<=’   rel\_factor | rel\_factor ‘==’ rel\_factor | rel\_factor ‘!=’ rel\_factor

rel\_factor: var\_name | const\_value | expr

<br/><br/> 

expr: expr ‘+’ term | expr ‘-’ term | term

term: term ‘\*’ factor | term ‘/’ factor | term ‘%’ factor | factor

factor: var\_name | const\_value | ‘(’ expr ‘)’

<br/><br/> 

var\_name, proc\_name: NAME

const\_value: INTEGER

<br/><br/> 

## 2.2 PKB contents

Design abstractions: AST (with Follows, Parent), Modifies, and Uses (for statements)

Others: You may include additional data structures that you find useful in implementing SPA. Implementations that do not contain an AST are acceptable, as long as Follows, Parent, and pattern matching are stored and computed correctly.

## 2.3 PQL queries and Query Processor for the prototype

Queries include optional **such that** and **pattern** clauses. Each of these clauses can appear at most once in a query.  For example:

assign a; while w;

**Select** a **such that** Follows (w, a) **pattern** a ("x", \_)

**such that** clause can involve the following relationships:

Follows, Follows\*, Parent, Parent\*                        

Modifies, and Uses (for statements)

**pattern** clause can contain pattern specification for assignments of the form:  a (entRef, expression-spec), where:

entRef: synonym | ‘\_’ | ‘"’ IDENT ‘"’

expression-spec:   ‘\_’ ‘"’ factor ‘"’ ‘\_’ | ‘\_’

factor: var\_name | const\_value

var\_name: NAME

const\_value: INTEGER

Query Evaluator should produce results for any query. In particular, in case a query refers to program line numbers or names of variables that do not exist in a SIMPLE source, Query Evaluator should return an empty result. You may also print informative error message for your own convenience.

<br></br>

**Grammar definition of PQL subset for the prototype:**

**Lexical tokens:**

LETTER: A-Z | a-z -- capital or small letter

DIGIT: 0-9

IDENT: LETTER (LETTER | DIGIT)\*

NAME: LETTER (LETTER | DIGIT)\*

INTEGER: DIGIT+

<br/><br/>

synonym: IDENT

stmtRef: synonym | ‘\_’ | INTEGER

entRef: synonym | ‘\_’ | ‘"’ IDENT ‘"’

<br/><br/>

**Grammar rules:**

select-cl: declaration\* ‘**Select**’ synonym [ suchthat-cl ]   [ pattern-cl ]

declaration: design-entity synonym (‘,’ synonym)\* ‘;’

design-entity: ‘stmt’ | ‘read’ | ‘print’ | ‘while’ | ‘if’ | ‘assign’ | ‘variable’ | ‘constant’ | ‘procedure’

<br/><br/>

suchthat-cl: ‘**such that**’ relRef

<br/><br/>

relRef: ModifiesS | UsesS | Parent | ParentT | Follows | FollowsT

ModifiesS: ‘Modifies’ ‘(’ stmtRef ‘,’ entRef ‘)’

UsesS: ‘Uses’ ‘(’ stmtRef ‘,’ entRef ‘)’

Parent: ‘Parent’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

ParentT: ‘Parent\*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

Follows: ‘Follows’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

FollowsT: ‘Follows\*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

<br/><br/>

pattern-cl: ‘**pattern**’ syn-assign ‘(‘entRef ’,’ expression-spec ’)’ 

// syn-assign must be declared as synonym of assignment (design entity ‘assign’).

entRef: synonym | ‘\_’ | ‘"’ IDENT ‘"’

expression-spec:    ‘\_’ ‘"’ factor ‘"’ ‘\_’ | ‘\_’

factor: var\_name | const\_value

var\_name: NAME

const\_value: INTEGER

<br/><br/>

As shown by the grammar, the queries have at most one “such that” and one “pattern” clause.

# 3. Discover and document abstract APIs for design abstractions

Also see [Section 7](#7-documentation-of-abstract-apis) in Project Report Format in [Appendix A](#appendix-a-project-report-format).

To help you discover your APIs for PKB and Query Evaluator, you may start by answering the following questions. In each sub-section below, describe in plain English how SPA components work with design abstractions, following examples in the course materials. Please do not include your answers in your report (you may attach them in the Appendix).

Note: Feel free to shorten or abbreviate repetitive steps. For each interaction, continue description until you feel you are ready to switch to document a given API. Include as many steps in your answers as you think is enough for you to get useful feedback.

```
    procedure main {
01        read x;
02        read y;
03        while (y != 0) {
04              x = x / y;
05              read y; }
06        print x;}
```

Base your answers on the following SIMPLE source and PQL queries.

**Queries:**

assign a; statement s; variable v;

* **Select** a **pattern** a (“x”, \_“y”\_)
* **Select** s **such that** Follows (1, s)
* **Select** s **such that** Follows (s, 3)
* **Select** s **such that** Follows\* (1, s)
* **Select** s **such that** Follows\* (s, 3)
* **Select** s **such that** Parent (3, s)
* **Select** s **such that** Parent (s, 5)
* **Select** s **such that** Parent\* (3, s)
* **Select** s **such that** Parent\* (s, 5)
* **Select** v **such that** Modifies (1, v)
* **Select** a **such that** Modifies (a, “x”)

## 3.1 Parser → ProcTable, Parser → VarTable

Write a sequence of steps describing how Parser works with ProcTable and VarTable.

For example:

1. Insert “main” to ProcTable, return index
2. Insert “x” to the VarTable, return index

## 3.2 Parser → AST

Write a sequence of steps describing how Parser builds an AST when parsing procedure Main.

Hint: Continue with the example discussed in the lecture.

## 3.3 Parser → Follows, Parser → Parent

Describe how Parser works with Follows and Parent.

For example:

Parser must set Follows (1, 2)

## 3.4 Query Processor → AST, Query Processor → VarTable

Describe how Query Processor works with AST and VarTable when evaluating query Q1.

*Hint*: Query Processor must traverse the AST (depth-first order) and find subtrees that match pattern.

For example, you could start off as follows:

1. Get root of procedure main, return p
2. Get first child of p, return p
3. isMatch (p, “assign”) – no

etc.

## 3.5 Query Processor → Follows

Describe how Query Processor works with Follows when evaluating Q2, Q3, Q4 and Q5.

## 3.6 Query Processor → Parent

Describe how Query Processor works with Parent when evaluating Q6, Q7, Q8 and Q9.

## 3.7 Parser → Modifies for assignment statements

Describe how Parser works with Modifies when parsing statements 1 and 4.

## 3.8 Query Processor → Modifies for assignment statements

Describe how Query Processor works with Modifies when evaluating Q10 and Q11.

# 4. Suggested iteration phases

* At the start: arrange one or more meetings to set up an overall plan for the prototype development:
    1. Allocate responsibilities to team members
    2. Set up communication channels
    3. Agree on the development process (e.g., whether or not do mini-iterations)
    4. Come up with your abstract APIs for the PKB and Query evaluator.
* Write SPA system acceptance test cases. Your SPA prototype should pass these system acceptance tests at the end of the iteration. Each test case should consist of a description of purpose, SIMPLE source, PQL query (or queries) and their expected results (so that you know if your SPA has produced correct results or not).
* Develop SPA prototype
* At the end:
    1. Run system acceptance tests
    2. Write report

# 5. Testing your prototype

We will test your SPA at the end of the project using **AutoTester**. Plan for testing (and other quality controls such as reviews), and let quality control be an integral part of your implementation approach. The documentation and AutoTester files that need to be integrated with your submission can be found in LumiNUS -> CS3203 -> Files -> Tools. Alternatively, you may start your implementation from the sample Visual Studio 2019 solution that can be found in LumiNUS -> CS3203 -> Files -> Tools.

* Plan to spend 1/3 of your effort on testing.
* Store your test cases so that you can replay them as needed. Use **AutoTester** for regression testing (automatically replaying system tests).
* Test your parser on a variety of SIMPLE sources.
* Write system acceptance tests before you start development of the SPA prototype. Your SPA prototype should pass these system acceptance tests at the end of the term.
* Test each type of query conditions (g., Follows, Modifies and pattern) and various combinations of query conditions (e.g., Follows + pattern and Modifies + pattern) that are allowed in the prototype.
* Write unit tests as soon as you start writing code. Some tests may be written even before you write code, based on the given requirements.

# 6. Bonus points

Be sure that you implement well-tested basic functionality of the prototype before you attempt any extension for bonus points.

There are plenty of possible extensions as your prototype implements only a small subset of PQL. On SPA Source Processor side, you could extend SIMPLE and/or add more design abstractions. It is up to you to extend SPA Source Processor, be sure that you also extend PQL and Query Processor accordingly. On Query Processor side, you could add **and** in query specifications.

Discuss your ideas for bonus points with your consultation tutor before starting to work on them.

# 7. A checklist of implementation issues

This section is not a sequence of development activities. It is a checklist of issues you should address, for your reference only.

## 7.1 SPA Source Processor / PKB

* Parser for the required set of SIMPLE.
    1. The predictive (recursive descent, top-down) parser is the simplest solution for the prototype.
    2. When your parser encounters the first error, it should print meaningful error messages and terminate execution. Production parsers perform error recovery which allows them to continue parsing after finding an error. Your parser does not have to do error recovery.
    3. When your parser encounters an error in the source program, it should print meaningful error message and terminate parser execution. Query evaluation should not be allowed.
* VarTable and VarTable generation actions:
    1. Based on the abstract VarTable API, write a concrete VarTable API, i.e., a public interface for a class implementing VarTable.
    2. Choose a data representation for VarTable, justify your choice, and implement its public interface operations.
* AST and AST generation actions:
    1. Based on the abstract AST API, write a concrete AST API, i.e., a public interface for a class implementing AST.
    2. Implement AST generation actions in P
    3. Choose a data representation for AST, justify your choice, and implement its public interface operations.
* Relationships Modifies and Uses for statements:
    1. Based on the abstract Modifies API, write a concrete Modifies API, i.e., a public interface for implementing Modifies.
    2. Choose a data representation for Modifies, justify your choice, and implement its public interface operations.
    3. Repeat a) and b) for Uses.

## 7.2 Query Processor
* Write down validation rules for queries.
* Split Query Processor into Query Pre-processor and Query E
* Query Pre-processor parses and validates each query, and then generates an internal representation (e.g., a query tree) for the query. Implement Query Pre-processor in a similar way as the parser for SIMPLE.
* Query Evaluator receives the internal representation of the query and evaluates it, consulting PKB when necessary.

## 7.3 User Interface

There is no need to extend the given GUI or implement your own GUI yet. Focus on developing and testing your SPA functionality.

# 8. Report

Follow the Project Report Format given in [Appendix A](#appendix-a-project-report-format).

There is no page limit for the report, and the ideal length highly depends on the writing style of the team. When in doubt, please consult the teaching team for advice.

Avoid repeating material contained in the Handout. If necessary, simply make a reference to the specific section of the Handout.

# 9. Rough marking scheme

Iteration 1 accounts for **15%** of the final grade. The maximum mark for Iteration 1 is **100** marks from AutoTester Evaluation. (Weightage is subject to change without prior notice.)

## 9.1 AutoTester Evaluation

All submissions are evaluated by AutoTester with a short (< 100 lines) but complicated source program and ~450 (mostly valid) queries.

The failed test cases will be analyzed to identify the number of unique errors and determine the severity of the errors. For example, if a system outputs an extra punctuation in the output, which causes multiple test cases to fail, it is still counted as one minor error since it is just an output (but not logical) issue. In contrast, if a system goes into an infinite loop for a particular type of queries due to a logical issue, it is counted as one major error.

<!-- ## 9.2 Report

The reports are marked based on the following criteria:

* Overall quality - Make your report clear and readable.
* Content - Cover all important issues as outlined in [Appendix A](#appendix-a-project-report-format). Include any other content information you consider useful for understanding your prototype. Make it as concise as possible but complete. Use good examples to illustrate your design.
* Level of details - Provide enough (but not too much) details. A description which is too abstract is not informative, whereas one with too much detail makes it difficult to see the main points.
* PKB API documentation - Show concise yet complete set of PKB APIs and document them properly. -->

## 9.2 Additional Notes

* The marking process is not mark-for-mark but ranking-based. In other words, having 1 unique minor error from AutoTester Evaluation or 1 piece of information missing from the report does not directly cause a certain number of marks to be deducted. Instead, the issues identified will be used to rank the submissions and the marks will be derived from the ranking. The teaching team will make sure that all submissions are evaluated in a consistent and fair manner.
* Individual penalty / bonus is possible if someone in the team is making very little / a lot of contributions. Please let the teaching team know about such cases through the Peer Review which will be open right after the deadline. We will arrange a meeting with your team to discuss about such matters.
* Code Review will be conducted on your system and the comments will be sent to you. It will be counted towards your marks for Iteration 3 so please remember to address the comments by then.

# Appendix A: Project Report Format

# 1. Scope of the prototype implementation

Indicate whether you have met basic requirements for the prototype described in the assignment.

Describe here any bonus features you have implemented.

# 2. Development plan     

Plan the tasks and activities for each team member. Activity is a smaller work unit than Task. For example, you may have an activity such as testing the interface to AST. Tasks consist of activities. Define activities of a size that you feel comfortable planning with. **Indicate when each activity is carried out by whom** and **explain the rationale behind your plan.**

![figure-16](images/fig16.png)

<!-- TODO: change to screenshot if the rest remain as screenshots
| | Iteration 1| | | | |
|-|------------|-|-|-|-|
|Team member | Activity 1 | Activity 2| Activity 3| Activity 4| ... |
|Mary| \* | | \* | | |
|John| | \* | | | |
|Suzan| | | | | |
|Jack| | | | | | -->

# 3. SPA design

## 3.1 Overview

Give an overview of your main SPA components and briefly describe the way they interact. Do not repeat information from the course materials. Use UML diagrams when needed.

## 3.2 Design of SPA components

Describe your main SPA component in detail. Include at least the following information:

1. **SPA Source Processor design**: Describe how you parse and validate SIMPLE source code. Explain when and how your PKB is populated by Parser / Design Extractor.
2. **PKB design**: Explain the structure of your PKB, as well as when and how it is used.
3. **Query processing**: Explain how you parse and validate the queries, the data representation for the queries, and how you evaluate the queries.

<!-- Explain your query validation. A sample query validation rule is: "Check if all relationships have the correct number and types of arguments". DO NOT provide procedural description (pseudocode) of how Query Pre-processor checks the rules. Very briefly, describe how you encode validation rules, and how you perform query validation.

Describe your design and implementation of Query Evaluator - describe the data representation for program queries (query tree) and how your Query Evaluator works.  -->

## 3.3 Component interactions

Include any UML diagram that you have found useful. For each diagram, explain how you have used it (e.g., in project planning, communication, test planning or in other situations), and comment on the value it has added to your project.

# 4. Documentation and coding standards

* Summarize your naming conventions and other standards you have adopted for documenting abstract APIs.
* State the coding standards adopted by your team.
* Comment on what you have done to enhance the correspondence between abstract APIs, and their concrete API counterparts (C++ classes).

# 5. Testing

Describe your approach to testing. Comment on the testing experience gained from this project. Be sure that you understand the role of the given AutoTester, integrate it with your SPA, and use it to automate regression testing throughout the project.

## 5.1 Test plan

Your test plan should explain the activities you have conducted during all phases of testing and describe when (or how often) these activities were conducted throughout this iteration. Focus more on System testing and explain how you have designed your testcases to cover the SPA requirements. Also, explain about the process used to run these testcases (regression testing, any scripts, bug tracking, etc).

## 5.2 Examples of test cases of different categories

(This is in addition to the system acceptance tests you submit with your SPA code.)

* Unit Testing
    1. Provide TWO samples of specific unit test cases for SPA Source Processor, and two for Query Processor.
    2. If you have used assertions, describe how and show examples.
* System (Validation) Testing
    1. Provide TWO sample test cases in the AutoTester format.

Document each test case in a standard way as follows:

*Test Purpose*:  Explain what you intend to test in this test case.

*Required Test Inputs*: Explain what program module (or the whole system) you test and what input must be fed to this test case.

*Expected Test Results*:  Specify the expected results for this test case.

# 6.  Discussion

Free format. Here are examples of issues that you might address:

(Do not feel obliged to address all of them and you can discuss issues not mentioned here.)

* What worked fine for you? What was a problem?
* What would you do differently if you were to start the project again?
* What management lessons have you learned?

# 7. Documentation of abstract APIs

Write APIs for the design abstractions listed below. After drafting your initial APIs, refine, simplify and consolidate your APIs.

## 7.1 VarTable
## 7.2 ProcTable
## 7.3 AST
## 7.4 Follows, Follows*
## 7.5 Parent, Parent*
## 7.6 Modifies for assignment statements
## 7.7 Uses for assignment statements

Comments:

* APIs for Follows, Follows\*, Parent, Parent\* can be defined separately from AST, or as part of AST API.
* Please follow the examples from the course materials to document your API. Remember to use **abstract types**, and describe **normal and abnormal behaviors**.
* Appendix might contain the answers for Section 3 of this document (Discover Abstract APIs for design abstractions).

# Appendix B: Guidelines for LumiNUS Submission

For your convenience (optional, not mandatory), we have provided a python script which will perform some (not all) of the submission requirements. The python script and its accompanying instructions are as described in [Appendix C](#appendix-c-running-check-submission-py). Nonetheless, you are responsible for ensuring that your submission adheres to the guidelines.

**How to submit:**

Create a folder called **Team\<XX\>** with your code, documentation and supplementary information. Archive this folder in an archive called **Team\<XX\>.zip**, where \<XX\> is your team's number.

Submit the archive via LumiNUS:

* LumiNUS -> CS3203 -> Files -> Student Submission -> Iteration 1

**What to submit:**

Please include the following inside the folder **Team\<XX\>**:

<!-- 1. **Team\<XX\>.pdf**: Your team’s report, in PDF format. -->
1. **Tests\<XX\>**: Folder containing at least THREE test cases, written in AutoTester format. Each test case should be a pair of files: SIMPLE program and its corresponding query file, as described below. You should be able to run Autotester using these files as argument, ie: exe Sample\_source.txt Sample\_queries.txt out.xml

    1. **\<TEST-DESCRIPTION\>\_queries.txt**: Queries file that is written in the AutoTester format, each queries.txt includes comprehensive testing for each type of query condition (at least 3 for Follows, at least 3 for Modifies, etc…) and 10 queries for various combinations of query conditions (e.g., two for Follows + pattern, three for Modifies + pattern, etc.).

    2. **\<TEST-DESCRIPTION\>\_source.txt**: Source file for SIMPLE program, corresponding to the queries file.
    
3. **Code\<XX\>: Visual Studio solution folder** containing (at least):

    1. **source**: Folder containing the source code of SPA.

    2. **sln**: Visual Studio 2019 Solution file (and its additional project files and directories). The solution (and all project included) should build without errors in "Release" configuration.

    3. **txt**: Readme with basic instructions on how to compile and run the AutoTester on your SPA, the name of your solution that has to be built, the path to the executable produced. Mention also which Visual Studio version to use and which configuration to use (Release/Debug). In case no VS version and configuration are mentioned, we will build and run using VS2019 in Release configuration. Do ensure that the solution files from your submission build and produce the correct executable.

    4. **Contact.csv**: CSV file containing your team’s contacts (Name, Mobile, Email).

4. **bonus**: Folder to contain the code and tests for extra features implemented:
    * **source**: Folder to contain the source code for the SPA with bonus features, if it is different from the basic SPA.
    * **txt**: Readme with instructions on how to compile and run your SPA, and any other information we may need in order to test your SPA, with test cases provided by you and our own test cases.
    * **Tests**: Folder to contain test cases in Autotester format (See point B).

**What not to submit:**

Please do not include any unnecessary files such as temporary files or binaries:

1. **.vs**: Temporary files generated by Visual Studio.
2. **.git**: Git files generated by git, containing your git history.
3. **Debug**: Debug binaries generated by building and linking the project.
4. **Release**: Release binaries generated by building and linking the project.

**Important notes:**

* We use **AutoTester** to test your submission. Ensure that your code is integrated and works correctly with AutoTester.
* We will test your implementation with a set of SIMPLE source codes and PQL queries. Failed test cases will be discussed at your first consultation after the submission.
* Please use the **sample SIMPLE code** from the [Downloads (updated week 2)](wiki/Downloads-(updated-week-2)) page to verify that your parser will be able to parse our test cases. Also, note that the source code and queries are **case-sensitive**, so check that your SPA accepts and computes results according to correct casing (see AutoTester examples). In case we cannot compile your code or run SPA at all, we will contact you so that you can fix the problem. For that, please do not forget to include your contact information (see above) and be available after submission.
* If the SPA does not return an answer for a PQL query after **5,000ms**, we assume an 'infinite loop' situation and the test case is considered failed.

# Appendix C: Running check-submission.py

You may wish (optional, not mandatory) to run a python script to check if your submission adhered to the basic requirements of our guidelines. It will check for existence of certain required items and check of non-existence of certain excluded items according to out guidelines.  This is a tool to help you check your submission and you are still responsible for your submission.  

**Installing and setup:**

* Download the script check-submission.py from the [Downloads (updated week 2)](wiki/Downloads-(updated-week-2))  page.

* Download the latest version of Python from https://www.python.org/downloads/. You may download any version of Python, the script is written to work with both Python 2 and 3.

* Install Python by double clicking on the executable that you have downloaded. You can install with default options, and you would not need to disable path length limits. Once complete you will reach this screen:

![figure-5](images/fig5.png)

* Copy **check-submission.py** to the folder containing **Team\<XX\>**.

![figure-6](images/fig6.png)

**How to use the tool:**
* Right click on **check-submission.py** and select Edit with IDLE 3.7 (32-bit). Your options may defer by the python version.

![figure-7](images/fig7.png)

* In IDLE, select Run > Run Module. You will see a similar output to the screenshot provided below:

![figure-8](images/fig8.png)

* Follow the recommendations to fix your submission, and rerun again (step 2). If successful, the output of the last line will be *Project conforms to basic submission requirements*.

![figure-9](images/fig9.png)
