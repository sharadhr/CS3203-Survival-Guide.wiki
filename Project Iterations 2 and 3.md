# Page is under construction. Information may not be accurate.

![under_construction](images/under_construction.png)

* [Introduction](#introduction)
* [Revision of the Prototype](#revision-of-the-prototype)
* [Iteration 2 Submission Instructions](#iteration-2-submission-instructions)
* 1\. [The scope of implementation in Iteration 2](#1-the-scope-of-implementation-in-iteration-2)
    * 1.1 [Parsing source language SIMPLE](#11-parsing-source-language-simple)
    * 1.2 [PKB contents](#12-pkb-contents)
    * 1.3 [Query Processor](#13-query-processor)
    * 1.4 [Query Evaluator](#14-query-evaluator)
    * 1.5 [Extensions](#15-extensions)
    * 1.6 [Constraints](#16-constraints)
* 2\. [Report](#2-report)
* 3\. [Rough marking scheme](#3-rough-marking-scheme)
* [Iteration 3 Submission Instructions](#iteration-3-submission-instructions)
* 4\. [Suggested scope of implementation in Iteration 3](#4-suggested-scope-of-implementation-in-iteration-3)
    * 4.1 [Challenges in Iteration 3](#41-challenges-in-iteration-3)
    * 4.2 [Extensions](#42-extensions)
    * 4.3 [Constraints](#43-constraints)
* 5\. [Report](#5-report)
* 6\. [Rough marking scheme](#6-rough-marking-scheme)
* [Appendix A: Project Report Format](#appendix-a-project-report-format)
    * [Cover page](#cover-page)
    * 6.1\. [Achievements and problems in this iteration](#61-achievements-and-problems-in-this-iteration)
    * 6.2\. [Describe project plans](#62-describe-project-plans)
        * [Plan for the whole project](#plan-for-the-whole-project)
        * [Plan for this development iteration](#plan-for-this-development-iteration)
    * 6.3\. [SPA design](#63-spa-design)
        * 6.3.1 [Overview](#631-overview)
        * 6.3.2 [Design of SPA components](#632-design-of-spa-components)
            * a. [Validating program queries](#a-validating-program-queries)
            * b. [Design and implementation of query evaluator](#b-design-and-implementation-of-query-evaluator)
        * 6.3.3 [Document important design decisions](#633-document-important-design-decisions)
    * 6.4\. [Extensions to SPA](#64-extensions-to-spa)
    * 6.5\. [Coding standards and API development experiences](#65-coding-standards-and-api-development-experiences)
    * 6.6\. [Testing](#66-testing)
        * [Describe your test plan for this iteration in detail](#describe-your-test-plan-for-this-iteration-in-detail)
        * [Provide examples of test cases of different categories](#provide-examples-of-test-cases-of-different-categories)
    * 6.7\. [Discussion](#67-discussion)
    * 6.8\. [Abstract API](#68-abstract-api)
* [Appendix B: Guidelines for LumiNUS Submission and Presentation for Iteration 3](#appendix-b-guidelines-for-luminus-submission-and-presentation-for-iteration-3)
    * [LumiNUS Submission](#luminus-submission)
    * [Presentation in Week 13:](#presentation-in-week-13)
* [Appendix C: Example of Extension Definition](#appendix-c-example-of-extension-definition)

# Introduction

**Project overview**

You have completed Iteration 1 (Prototype), which covers a subset of the basic SPA requirements. Before moving on to the next iteration, you should read the comments from Iteration 1 carefully and think about how to address those comments. You should also consider revising your prototype in preparation for the subsequent iterations.

In Iterations 2 and 3, you are to extend the system from the previous iteration until it covers the full (i.e., basic + advanced) set of SPA requirements as described in the Wiki page of full SPA Requirements. At the end of each iteration, your system should be fully operational and can be tested against (at least a subset of) the SPA requirements.

In addition, you are required to define and implement some extensions of the specification and / or the GUI.

The scope provided in this document for each iteration can be adjusted. Please use the opportunity of weekly consultations to discuss your plans with your consultation tutor.

**Team work**

CS3203 is a team project and is evaluated as such. Different students may contribute in different way, according to their skills, abilities and project plans set by the whole team.  But all the students are expected to put similar effort to the project. 

All the students in team share equal responsibility for creating team spirit, and making the team work as a whole. Should a problem arise, each student must be willing to work towards resolving the problem. Do not hesitate to ask your consultation tutor for mediation - in the past almost all problems could be helped if addressed early. Each student should deliver work products according to the project plans set by the whole team. 

Reminder: Read this document ahead of approaching deadlines. Ask your lecturer or consultation tutor, should you have any queries.

# Revision of the Prototype

You have two development iterations in front of you, and SPA will get more complicated in time. What counts is that you succeed at the end, so set your priorities accordingly and adopt a long-term perspective.

Therefore, it is advisable for you to spend some time (e.g., roughly one week) in revising the prototype to set up a firm foundation for the subsequent iterations. You do not have to implement any new functionality in this revision stage. Just clean, refine your design and implementation, improve design decisions.

Do not rush into extending your prototype immediately. You may need a different set up for a full-blown SPA. Assess your prototype in the view of long-term development. **You may even decide to discard it and start anew.**

Here is a list of suggested activities for this revision stage:

1. Reflect on major decisions regarding how you organize the SPA program. Adopt simple and practical solution of how SPA components (Parser, Design Extractor or Query Evaluator) access data stored in the PKB
2. Revise your abstract APIs (if appropriate) and concrete APIs
3. Revise your coding standards.
4. Propose and compare at least two alternative design decisions for each of the following:

    &nbsp;&nbsp;&nbsp; a. Choice of the data representation for abstract syntax structure of SIMPLE program (e.g. AST)

    &nbsp;&nbsp;&nbsp; b. Choice of the representation for Modifies

    &nbsp;&nbsp;&nbsp; c. Strategies for Basic Query Evaluator (BQE) to process queries with multiple query clauses

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. The data structure for storing intermediate results as BQE evaluates query clauses/conditions one by one.

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ii. An algorithm to update the data structure storing intermediate results, as BQE evaluates query clauses/conditions.

* Remark: In BQE you do not consider optimizations by means of changing the evaluation order of query clauses/conditions.

# Iteration 2 Submission Instructions

**_Deadline_: Mon, 22 Mar, 2pm.**                      

**Submission:**

1. **Report**: Create a PDF file, named **Team<XX>.pdf**, where <XX> is your team number. (Project report format guidelines are provided in **Appendix A**.) The PDF file should include **the team number**, as well as **the full names, and email addresses of the team members.**
2. Submit Report to LumiNUS -> Files -> Student Submission -> Iteration 2.
3. Each team should submit only **one** copy of the report. For multiple submissions received from the same team, we will mark the most recent one.
4. You are strongly advised to **carefully read all sections** of this document to understand the requirements. When in doubt, contact the teaching team as soon as possible for clarifications.
5. Demonstrate your solution during the next consultation (e.g. on **Tue, 24 Mar**). You should use your own test cases during the demonstration. The test cases should illustrate the features you have added to the prototype, such as the ones related to procedures and with clauses.
6. Your code found in the VCS repository for Iteration 2 will be reviewed and the comments will be sent to you.
7. This iteration accounts for **5%** of the final grade. See [Section 3](#3-rough-marking-scheme) for the rough marking scheme.

**Late Submission Policy:**

Penalty for **report** submission within 24 hours after the deadline: 5 points (out of 25)
We will **not** accept your report after **Tue, 23 Mar, 2pm**.

# 1. The scope of implementation in Iteration 2

## 1.1 Parsing source language SIMPLE

Implement parser to parse complete source language SIMPLE, according to the SIMPLE grammar rules (Section 2 of the Wiki page).

## 1.2 PKB contents
* Follows, Parent
* Modifies, Uses (for all statements including procedure calls, as well as procedures)
* Calls, Next

## 1.3 Query Processor
* Implement Query Preprocessor to validate queries and build a query object. Write down the query validation rules and implement an appropriate approach for validation (e.g., table-driven validation).
* Implement **Basic Query Evaluator** (see [Section 1.4](#14-query-evaluator))
* Start planning the optimization strategies for Query Evaluator.

**The scope of PQL for Iteration 2:**

Queries should allow tuple or BOOLEAN in the select clause.

Queries should involve multiple **such that, with,** and **pattern** clauses, with any number of **and** operators, such as:

**Select** s **such that** … **and** … **and** … **with** … **and** … **such that** … **and** … **with** … **and** … **and** …

Queries should involve the following relationships:

Follows, Follows*, Parent, Parent*

Modifies, Uses (for all statements including procedure calls, as well as procedures)

Calls, Calls*

Next, Next*

<br></br>

Lexical tokens:

LETTER: A-Z | a-z -- capital or small letter

DIGIT: 0-9

IDENT : LETTER ( LETTER | DIGIT )*

NAME : LETTER ( LETTER | DIGIT )*

INTEGER : DIGIT+

synonym : IDENT

stmtRef : synonym | ‘_’ | INTEGER

entRef : synonym | ‘_’ | ‘"’ IDENT ‘"’

lineRef : synonym | ‘_’ | INTEGER

elem : synonym | attrRef

attrName : ‘procName’| ‘varName’ | ‘value’ | ‘stmt#’

design-entity : ‘stmt’ | ‘read’ | ‘print’ | ‘call’ | ‘while’ | ‘if’ | ‘assign’ | ‘variable’ | ‘constant’ |    

‘prog_line’ | ‘procedure’

<br></br>

Grammar Rules:

select-cl : declaration* ‘Select’ result-cl ( suchthat-cl | with-cl | pattern-cl )*

declaration : design-entity synonym ( ‘,’ synonym )* ‘;’

result-cl : tuple | ‘BOOLEAN’

tuple: elem | ‘<’ elem ( ‘,’ elem )* ‘>’

with-cl : ‘with’ attrCond

suchthat-cl : ‘such that’ relCond

pattern-cl : ‘pattern’ patternCond

<br></br>

attrCond : attrCompare ( ‘and’ attrCompare )*

attrCompare : ref ‘=’ ref

ref : ‘”’ IDENT ‘”’ | INTEGER | attrRef | synonym

//synonym must be of type ‘prog_line’

attrRef : synonym ‘.’ attrName

<br></br>

relCond : relRef ( ‘and’ relRef )*

relRef : ModifiesP | ModifiesS | UsesP | UsesS | Calls | CallsT |

      Parent | ParentT | Follows | FollowsT | Next | NextT |

ModifiesP : ‘Modifies’ ‘(’ entRef ‘,’ entRef ‘)’

ModifiesS : ‘Modifies’ ‘(’ stmtRef ‘,’ entRef ‘)’

UsesP : ‘Uses’ ‘(’ entRef ‘,’ entRef ‘)’

UsesS : ‘Uses’ ‘(’ stmtRef ‘,’ entRef ‘)’

// The first argument for Modifies and Uses cannot be ‘_’ because it is unclear whether the ‘_’ stands for a statement or a procedure.

Calls : ‘Calls’ ‘(’ entRef ‘,’ entRef ‘)’

CallsT : ‘Calls*’ ‘(’ entRef ‘,’ entRef ‘)’

Parent : ‘Parent’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

ParentT : ‘Parent*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

Follows : ‘Follows’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

FollowsT : ‘Follows*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

Next : ‘Next’ ‘(’ lineRef ‘,’ lineRef ‘)’

NextT : ‘Next*’ ‘(’ lineRef ‘,’ lineRef ‘)’

<br></br>

patternCond : pattern ( ‘and’ pattern )*

pattern : assign | while | if

assign : syn-assign ‘(‘ entRef ‘,’ expression-spec ‘)’

// syn-assign must be of type ‘assign’.

expression-spec :  ‘"‘ expr’"’ | ‘_’ ‘"’ expr ‘"’ ‘_’ | ‘_’

expr: expr ‘+’ term | expr ‘-’ term | term

term: term ‘*’ factor | term ‘/’ factor | term ‘%’ factor | factor

factor: var_name | const_value | ‘(’ expr ‘)’

var_name: NAME

const_value : INTEGER

if : syn-if ‘(’ entRef ‘,’ ‘_’ ‘,’ ‘_’ ‘)’

// syn-if must be of type ‘if’

while : syn-while ‘(’ entRef ‘,’ ‘_’ ‘)’

// syn-while must be of type ‘while’

## 1.4 Query Evaluator

Start by designing the best possible Basic Query Evaluator (BQE) that can correctly evaluate any query without optimizations. Query involving many relationships must be evaluated incrementally, in steps. In the design of BQE, pay attention to computing and representing intermediate query results.

Work out a strategy for Basic Query Evaluator to evaluate queries with multiple conditions.

Consider optimization strategies. BQE should be prepared to employ various optimization strategies such as re-arranging the order in which to evaluate relationships in a query and many others. You will have to experiment with various optimization strategies and that is why it is important that different optimization strategies can be plugged-into your BQE. BQE should not depend on any specific optimization strategy, but easily work with any optimization strategy you can think of.

You can cache intermediate query results as you evaluate query. But you cannot cache across queries, i.e., you should not use cached results computed in one query to evaluate another query.

The two main factors that have to do with effective query evaluation are (i) the size of the intermediate result and (ii) the evaluation time. Optimizations should reduce the size of the intermediate result and/or the evaluation time. Changing the order in which you evaluate relationships in a query, as well as extra information about the source program may help you evaluate queries in more effective way. Assess various optimizations analytically before you implement them.

## 1.5 Extensions

Students have to propose and formally define extensions of SPA. You are free to extend any part of the specification (SIMPLE source code, design abstractions, PQL specification) and / or the GUI. An example of an extension of the specification can be found at the end of this document in [Appendix C](#appendix-c-example-of-extension-definition). Note that this example is rather complex. You are not expected to propose similarly complex extensions. As for the GUI, possible extensions include (but are not limited to) display of information about the design entities, query history, and execution of the source program.

The proposal for such an extension should be discussed with the consultation tutor before the submission. The proposed extension should be defined and explained in **Iteration 2**, and fully implemented by the team (code and test cases) by the end of **Iteration 3**.

Note that the complexity of the proposed extension might vary from team to team. Your consultation tutor will advise you regarding the complexity of your extension. Different complexities will translate into different number of marks awarded to the team (if defined in Iteration 2 and implemented correctly in Iteration 3).

## 1.6 Constraints
Your solution must be scalable, therefore pre-computing Next*, Affects and Affects* for all program statements and storing it is not acceptable. Design efficient algorithms to compute Next*, Affects and Affects* on demand, during query evaluation.

# 2. Report
Structure your report as described in [Appendix A](#appendix-a-project-report-format).

Your report should describe your whole project. You can repeat some information from the previous report so that the report is complete and standalone. (We will NOT check your previous report for information.)

However, avoid repeating material contained in the Wiki page. If necessary, simply make a reference to the specific section of the Wiki page.

Integrate the new parts organically into the report and condense the existing parts. Do not forget to include the write-up on the extensions, and an updated set of APIs for PKB for all the implemented features.

# 3. Rough marking scheme

Iteration 2 accounts for **5%** of the final grade. The maximum mark for Iteration 2 is **25** marks: **20** from the write-up on the main system and **5** from the write-up on the extensions. Issues identified through the demo may lead to a deduction of up to **5** marks. (Weightage is subject to change without prior notice.)

## 3.1 Report

The reports are marked based on the same criteria as Iteration 1.

## 3.2 Demo

During the demo, your team is evaluated based on whether there is sufficient evidence that your team has done proper testing on the implemented features, and whether those features are working properly according to your test cases.

Teams that are not ready to do the demo may request to postpone it to the subsequent week. In this case, an additional deduction of 2 marks will be applied regardless of the outcome of the demo.

## 3.3 Additional Notes

* Once again, the marking process is not mark-for-mark but ranking-based.
* There will be no individual penalty / bonus for this Iteration. Nevertheless, please report to the teaching team as soon as possible if someone in the team is making very little contributions. Do take note it is important to work things out with these members so that they could catch up on contributions. Otherwise, the whole team might suffer (e.g., internal conflicts, lack of manpower).
* Code Review will be conducted on your system (in the GitHub repository) and the comments will be sent to you. It will be counted towards your marks for Iteration 3 so please remember to address the comments by then.

# Iteration 3 Submission Instructions

**_Deadline_: Fri, 16 Apr, 2pm.**

**Submission**:

1. **Report**: Create a PDF file, named Team<XX>.pdf, where <XX> is your team number. (Project report format guidelines are provided in [**Appendix A**](#appendix-a-project-report-format) at the end of this document.) The PDF file should include **the team number**, as well as **the full names, email addresses and phone numbers of the team members.** (We may need to contact you during testing.)
2. **Code**: Create one folder, named **Code<XX>**, where <XX> is your team number. It should contain a README file and the Visual Studio 2019 Solution with all your code (integrated with AutoTester) that we will build, run and test. Include here the code for the extensions.
3. **Test Cases**: Create one folder, named "Tests<XX>", where <XX> is your team number. It should contain all your system acceptance test cases for at least **THREE** SIMPLE programs. For each SIMPLE program, the test cases should cover full (basic + advanced) SPA requirements.
4. Place the report and the Code and Test folders in another folder named **Team<XX>**, and archive it in a file named **Team<XX>.zip**. Submit the archive via LumiNUS: **LumiNUS -> CS3203 -> Files -> Student Submission -> Iteration 3**.
5. Detailed guidelines for LumiNUS submission are given in [**Appendix B**](#appendix-b-guidelines-for-luminus-submission-and-presentation-for-iteration-3).
6. Each team should submit only one copy of the report and code. For multiple submissions received from the same team, we will mark the most recent one.
7. Your code submitted on LumiNUS will be reviewed and graded. The grade for this code review counts towards the final grade.
8. You are required to give a project presentation in Week 13. See [**Appendix B**](#appendix-b-guidelines-for-luminus-submission-and-presentation-for-iteration-3) for guidelines. A schedule will be posted in LumiNUS one week before.
9. This iteration accounts for 45% of the final grade. See [**Section 6**](#6-rough-marking-scheme) below for details.

**Late Submission Policy:**

* Penalty for report submission within 24 hours after the deadline: 2 points (out of 40)
* Penalty for code submission within 24 hours after the deadline: 6 points (out of 40)
* We will not accept your report and/or code after **Sat, 17 Nov, 2pm**. If you do not submit by then, **your score for Iteration 3 will be 0**. 

# 4. Suggested scope of implementation in Iteration 3

Full SPA requirements as described in the Wiki page Full SPA requirements.

(Note: Your priority for this iteration should be on completing the full SPA requirements. You should consider implementing extensions only if you have sufficient time and manpower to spare. Please discuss with your consultation tutor and formulate your plan accordingly.)

## 4.1 Challenges in Iteration 3
* Affects and Affects*,
* Query evaluation optimization strategies,
* System testing for your full SPA

## 4.2 Extensions
Students should implement and test in Iteration 3 the extensions of the SPA proposed in Iteration 2. Minor changes to the proposed definition are allowed. Present the details in the report, and submit your code and test cases together with Iteration 3 of the SPA.

Alternatively, students might choose to implement the extension proposed in [Appendix C](#appendix-c-example-of-extension-definition), instead of the proposed extension. Please let your consultation tutor know about your decision.

Once the extension is implemented, your system should still follow (and work accordingly) to the main specification of the SPA. **Extensions should only add functionalities, not change functionalities.**

Note that the complexity of the proposed extension might vary from team to team. Your TA will advise you regarding the complexity of your extension. Different complexities will translate into different number of marks awarded to the team (if defined and implemented correctly).

## 4.3 Constraints

Your solution must be scalable, therefore pre-computing Next*, Affects and Affects* for all program statements and storing it is not acceptable. Design efficient algorithms to compute Next*, Affects and Affects* on demand, during query evaluation. Please follow the instructions for Iteration 2.

# 5. Report

Follow the Project Report Format given in [Appendix A](#appendix-a-project-report-format) at the end of this document.

It is important to make your report clear and readable. Make it as concise as possible, but also complete. Use good examples to illustrate your design.

Emphasize in the report whatever you think is a strong point in your project that may affect your grade (e.g., design solutions to the challenges in Iteration 3, well thought-out design decisions, extensive system testing and extensions). Be brief about things that we already know well.

Your report should describe your whole project. You can repeat some information from other reports so that your report is complete and standalone. (We will NOT check the past reports for information).

However, avoid repeating material contained in the Wiki page. If necessary, simply make a reference to the specific section of the page.

Do not forget to update the write-up on the extensions and the documentation for the PKB APIs.

# 6. Rough marking scheme

Iteration 3 accounts for **45%** of the final grade. The maximum mark for Iteration 3 is **45** marks: **28** from AutoTester Evaluation, **5** from Report, **2** from Code Review, **6** from Presentation and **4** from Extensions. (Weightage is subject to change without prior notice.)

## 6.1 AutoTester Evaluation

All submissions are evaluated by AutoTester with a long (~500 lines) and complicated source program with ~500 (mostly valid) queries.

The failed test cases are analyzed in the same way as Iteration 1.

## 6.2 Report

The reports are marked based on the same criteria as Iteration 1.

## 6.3 Code Review

The evaluation is based on whether there are unresolved issues from the previous iterations and whether there are new issues identified in Iteration 3.

## 6.4 Presentation

The presentations are evaluated based on content (e.g., introduction, component-specific design and design decisions, testing) and style (e.g., presence, eye contact, look & feel of the slides, teamwork).

## 6.5 Extensions

The extensions are evaluated based on the correctness of the implementation and the quality of the write-up in the report.

## 6.6 Additional Notes

* The marking process is not mark-for-mark but ranking-based.
* Individual penalty / bonus is possible if someone in the team is making very little / a lot of contributions. Please let the teaching team know about such cases through the Peer Review which will be open right after the deadline. We will arrange a meeting with your team to discuss about such matters.

# Appendix A: Project Report Format

## Cover page

CS3203, date

Project team: team# &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Consultation Hour:

Team members:

Group-PKB:

name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; matric number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; e-mail

Group-PQL:

name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; matric number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; e-mail

## 6.1. Achievements and problems in this iteration

* The scope of SPA implemented in this iteration (SIMPLE and PQL grammars).
* Any special achievements and/or problems.

## 6.2. Describe project plans    

Describe your plan for the whole project, for this development iteration and the timeline of the activities conducted. 

### Plan for the whole project

Plan your task assignment during the project. **Tasks** correspond to considerably large work units such as: design parser for subset of SIMPLE, design PKB API, etc. Define tasks of such size that you feel comfortable with planning. Indicate when each activity is carried out by whom and **explain the rationale behind your plan**.

<!-- TODO: make table in md -->
![figure-10](images/fig10.png)

### Plan for this development iteration

Plan your activity assignment during this development iteration. **_Activity_** is a smaller work unit than task, for example, you may have an activity such as test interface to AST. Tasks consist of activities. Define activities of such size that you feel comfortable with planning. Remember to set deadlines for the activities and include them in your plan.

![figure-11](images/fig11.png)

## 6.3. SPA design

### 6.3.1 Overview

Give an overview of your main SPA components and describe the way they interact. Do not repeat information from the Wiki page. If you use a similar design with the one presented in the Wiki page, explain only the parts that are different or not fully included in the Wiki page.

Use UML diagrams when needed. For each diagram that you draw, explain how you used it (e.g., in project planning, communication, test planning or in other situations), and comment on the value a diagram added to your project.

**_Hint_**: Refine UML sequence diagrams given in examples into more detailed sequence diagrams showing communication between SPA functional components and specific data abstractions in PKB.

### 6.3.2 Design of SPA components

Describe your main SPA component in detail and the important design decisions. Include at least the following information:

* SPA front-end design - Describe how you parse and validate SIMPLE source code. Explain when and how you populate your PKB (design extractor).
* PKB design - Explain your PKB structure and when/how PKB is used.
* Query processing - Include at least the following:

#### a. Validating program queries

Describe query validation rules, only in case there is some difference as compared to what you described in your previous assignment. An example of query validation rule is: “checking if all relationships have correct number and types of arguments, as defined in PQL grammar in the Wiki page”. DO NOT provide procedural description (pseudocode) of how Query Pre-processor checks the rules.

If you use a table-driven approach to query validation – show the structure of your tables.

#### b. Design and implementation of query evaluator

* Describe data representation for program queries.
* Describe your strategy for Basic Query Evaluation (BQE).
* Describe optimizations.
* Discuss detailed design decisions regarding BQE and optimizations.

### 6.3.3 Document important design decisions

You may include the documentation of your design decision in the description of the SPA components (Section 3.2), or as a separate subsection.

Follow guidelines in lecture notes and in-class activities to analyze, justify and document detailed design decisions. Pay attention to clarity of the description.

Address detailed design decisions related to data representations for design abstractions (ADTs) in PKB, any other solutions to speed up access to information stored in PKB, algorithms to fetch data from PKB during query evaluation, and any other issues that you consider important, except query evaluation (which is addressed in separate section).

Design patterns provide standardized solutions to design problems. By applying a design pattern, you usually win more flexibility, but an overall program solution may be more complex to work with. Always evaluate carefully the trade-offs involved in terms of expected benefits and the cost of applying a design pattern. Apply a design pattern only if the benefits outweigh the cost.

If you have applied design patterns in implementing SPA, document them in this section:

* Explain the design problem and pattern you applied.
* Document expected benefits and costs of applying a design pattern.
* Document the actual benefits and costs of a design pattern that you experienced in the project after applying it.

## 6.4. Extensions to SPA

This section describes the extensions proposed. The section should contain the **definition** of the extensions, a brief overview of the **implementation challenges** (and how they affect the SPA components), the **schedule** for implementing the extension, and the **test plan** to ensure that the extension is correctly implemented.

## 6.5. Coding standards and API development experiences

1. Briefly state (or provide a reference) what kind of coding standards are adopted by your team.
2. Comment on how you used abstract PKB API to guide design of relevant C++ classes and how you keep abstract and concrete PKB API in sync with other.

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. Do you use same naming conventions in abstract PKB API and your C++ program?

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. Do you use typdef to map type names used in abstract PKB API to C++ types?

3. Comment on any experiences - problems and benefits - that you observed working from abstract PKB API towards C++ program.

## 6.6. Testing

Be sure that you understand the role of Autotester released to you, integrate it with your SPA, and use it to automate regression testing throughout the project.

#### Describe your test plan for this iteration in detail

Your test plan should explain the activities you have conducted during all phases of testing and describe when (or how often) these activities were conducted throughout this iteration. Focus more on System testing and explain how you have designed your testcases to cover the SPA requirements. Also, explain about the process used to run these testcases (regression testing, any scripts, bug tracking, etc).

#### Provide examples of test cases of different categories

1. Unit testing:
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. Provide TWO samples of specific unit test cases for PKB and TWO test cases for PQL.

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; b. If you used assertions, show examples.

2. Integration testing

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. Show communication among SPA components using UML sequence diagrams. Use sequence diagrams to plan integration testing and to indicate which component integrations you have tested.

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; b. Provide TWO sample integration test cases.

3. System testing

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. Provide TWO sample test cases in AutoTester format.

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; b. Explain in detail your testing strategies, any testing scripts you have used, and your bug tracking methodology.

**Document each test case in standard way as follows:**

_Test Purpose_:  Explain what you intend to test in this test case.

_Required Test Inputs_: Explain what program module (or the whole system) you test and what input must be fed to this test case.

_Expected Test Results_:  Specify the results to be produced when you run this test case.

_Any Other Requirements_: Describe any other requirements for running this test case; for example, to run a test case for a program module in isolation from the rest of the system, you may need to implement a simulated environment to call the test case. 

## 6.7. Discussion

Discuss problems encountered that affected project schedule.  In which areas do you plan to improve in the next iteration/next project?  Discuss any other project experiences and issues.

## 6.8. Abstract API

Include up to date documentation of your abstract APIs for PKB.

# Appendix B: Guidelines for LumiNUS Submission and Presentation for Iteration 3

## LumiNUS Submission

**How to submit:**
Create a folder called **Team<XX>** with your code, documentation and supplementary information. Archive this folder in an archive called **Team<XX>.zip**, where <XX> is your team's number.

Submit the archive via LumiNUS:

* LumiNUS -> CS3203 -> Files -> Student Submission -> Iteration 3

**What to submit:**

As we only use the source code from your submission archive for testing, please ensure that you have included all required files. In the folder called Team<XX>, include the following:

1. File **Team<XX>.pdf** containing the final report.
2. Directory called **Code<XX>** containing (at least):

    * Source code of SPA. 

    * Solution file (.sln) for Visual Studio 2019 (and additional project files). The solution (and all projects included) should build and run without errors in "Release" configuration.

    * txtfile with instructions on how to compile and run the auto-tester on your SPA, the name of your solution that has to be built and the path to the executable produced. Mention also which Visual Studio version to use and which configuration to use (Release/Debug). In case no VS version and configuration are mentioned, we will build and run using VS2019 in Release configuration. Do ensure that the solution files from your submission build and produce the correct executable.

    * The files you used to compile and run your auto-tester (mainly your TestWrapper class). Put them in a directory called _AutoTester_.

    * Test programs (projects) you used for testing your SPA (unit and integration), for example, your cppunit test files and/or any test files you developed for your own testing; put them in directories called _UnitTesting_ and _IntegrationTesting_.

    * If you implemented any bonus and/or extensions (any notable features), then include code for extra features in a directory extensionsas follows:

        * If your source code of SPA with additional features is different from the basic SPA, then put source files in a directory called source. If your extensions are integrated with the Basic SPA implementation, there is no need to have a separate directory source.

        * txtfile with instructions on how to compile and run your SPA, and any other information we may need in order to test your SPA.
    
    * Directory called **Tests<XX>** containing tests you used for System Testing. These tests should be written in AutoTester format. Organize your tests in a logical way and write a README file to explain how to run them. In addition, include testcases for your extensions, if any, in a directory called test_extensions.

**Important notes:**

* We use **AutoTester** to test your submission. Ensure that your code is integrated and works correctly with AutoTester. See the documentation for tools (e.g., https://bit.ly/cs3203-startupVS) for more information.
* We will test your implementation with a set of SIMPLE source codes and PQL queries. Failed test-cases will be discussed after your presentation.
* Please use the **sample SIMPLE code on LumiNUS -> CS3203 -> Files -> Tools** to verify that your parser will be able to parse our test cases. Also, note that the source code and queries are **case-sensitive**, so check that your SPA accepts and computes results according to correct casing (see AutoTester examples). In case we cannot compile your code or run SPA at all, we will contact you so that you can fix the problem. For that, please do not forget to include your contact information (see above) and be available after submission.
* If the SPA does not return an answer for a PQL query after **5,000ms**, we assume an 'infinite loop' situation and the test-case is considered failed.
* We evaluate your code organization and the match between your implementation and the abstract API calls described in the report.

## Presentation in Week 13:

Each team will be allocated to a 45-minute time slot. All team members must be present for the presentation at the allocated time slot. All presentations are private (i.e., you are not allowed to attend the presentation of another team).

The flow of the presentation is as follows:

* Presentation: 20 minutes
* Q & A: 10 minutes
* Discussion of failed cases: 15 minutes

What to cover during the presentation:

* How did you plan the development process?
* What features have you implemented? Any bonus features?
* What is the architecture of your system?
* Any achievements that you feel are important and that make your project special? Any solutions or approach that you think is unique and / or beneficial? Illustrate your points with examples.
* How did you test your system to ensure its correctness / efficiency?
* Any software engineering principles / practices that you have followed?
* Do NOT present things we already know from the Wiki page (e.g., what is SPA). You do not need to explain the design of every single component unless there is something special you want to tell us.
* Basically, you should make use of the presentation to sell your SPA and convince us that your hard work this semester deserves a good grade. Therefore, concentrate mainly on your achievements and those special features of your SPA.

# Appendix C: Example of Extension Definition

**Inter-procedural Affects and Affects\***

Inter-procedural AffectsBip (a1, a2) is defined between assignments in the same or in different procedures (Bip stands for branch into procedures). 

For two assignment statements a1 and a2 in the same procedure, if there are no procedure calls on any control path between a1 and a2, AffectsBip (a1, a2) = Affects (a1, a2)

However, if there are procedure calls between a1 and a2, or if a1 and a2 are in two different procedures, to compute AffectsBip, we will branch into procedures.

AffectsBip provides a programmer with more accurate picture of how the impact of assignments propagates through a SIMPLE program than Affects.

```
procedure Bill {
01      x = 5;
02      call Mary;
03      y = x + 6;
04      x = 5;
05      z = x * y + 2; }

procedure Mary {
06      y = x * 3;
07      call John;
08      z = x + y; }

procedure John {
09      if (i > 0) then {
10              x = x + z; } }
        else {
11              y = x * y; } }
```
![figure-12](images/fig12.png)

Dashed arrows show Next relationship as defined in the Wiki page. Solid arrows BranchIn to the procedures (as they are called) and BranchBack to the caller (as procedure execution is completed).

Suppose we want to find all assignments a such that AffectsBip (1, a). We traverse CFG along Next links from line 1 as long as we do not hit a procedure call. Line 2 is "call Mary". We suspend traversal of CFG for procedure Bill and BranchIn to the first line of procedure Mary (line 6) and traverse control flow paths in procedure Mary to find assignments affected by assignment 1. We find that assignment 6 is affected.

As procedure John is called in line 7, we BranchIn to the first line of procedure John. Exploring control flow paths in John, we find that assignments 10 and 11 are affected by assignment 1.

As there is path from 9 to 11 in procedure John on which x is not modified, we BranchBack to procedure Mary and continue analysis from line 8. We find that assignment 8 is affected by assignment 1.  Now we BranchBack to line 3 of procedure Bill and continue analysis. We find that assignment 3 is affected by assignment 1. As x is assigned a new value in line 4, we can stop analysis, the impact of assignment 1 will not propagate any further.

**_Extension a_: Simplified CFGBip and AffectsBip**

CFGBip is easier to define and AffectsBip is easier to compute if we assume that each procedure is called only once in a SIMPLE program (i.e., single-call-only assumption).

First, we define control flow relationship between program lines NextBip (n1, n2). NextBip is the same as Next except that we add BranchIn and BranchBack links for each procedure call, and remove Next links between procedure call and lines next to them.

**Definition 1: CFGBip, Simplified NextBip and NextBip\***

Construction of CFGBip:

1. Introduce dummy nodes so that a CFG for each procedure has exactly one exit node and a node for BranchBack control flow link.
    * If the last statement in a procedure P is "call Q" then dummy node is needed for BrachBack link from procedure Q to P.
    * If the last container statement in a procedure is "if" (and no statement follows the container statement) then a dummy node is needed for loop exit link.
1. Introduce BranchIn and BranchBack control flows.
2. Remove control flow links between any node "call P" and the node to which control flow returns after the execution of procedure P has been completed.

For any program lines n<sub>1</sub> and n<sub>k</sub>, relationship NextBip (n<sub>1</sub>, n<sub>k</sub>) holds iff n<sub>k</sub> can be executed immediately after n<sub>1</sub> in some execution sequence according to CFGBip. That is:

There is a control flow link between n<sub>1</sub> and n<sub>k</sub> in the CFGBip

Or

There is a chain of nodes n<sub>1</sub> -> n<sub>2</sub> -> …-> n<sub>k-1</sub> -> n<sub>k</sub> linked by control flow links in CFGBip and n<sub>2</sub>, .., n<sub>k-1</sub> are dummy nodes

A **control flow path** (n<sub>1</sub>, …, n<sub>k</sub>) in CFGBip is the one in which NextBip (n<sub>i</sub>, n<sub>i+1</sub>).

**NextBip\*** (n<sub>1</sub>, n<sub>k</sub>) holds for any program lines such that there is a control flow path from n<sub>1</sub> to n<sub>k</sub>.

**Definition 2: AffectsBip**

Let a1 and a2 be two assignment statements such that a1 modifies value of variable v and a2 uses the value of variable v. **AffectsBip** (a1, a2) holds if there is a control flow path in CFGBip from a1 to a2, i.e., NextBip*(a1, a2), such that v is not modified in any assignment statement on that path (excluding a1 and a2).

**_Extension b_: General case of CFGBip and AffectsBip**

Under single-call-only assumption, each procedure has at most one BranchIn link (when procedure is called) and one BranchBack link (when execution of a procedure is completed). If we relax single-call-only assumption, then any procedure that is called many times will have many BranchIn and BranchBack links. These links must be properly traversed to properly capture control flows in a program. For example, path 3, 4, 9, 10, dummy, 8 in a graph below is not a valid control flow path.

```
procedure Bill {
01      x = 5;
02      call Mary;
03      y = x + 6;
04      call John;
05      z = x * y + 2; }

procedure Mary {
06      y = x * 3;
07      call John;
08      z = x + y; }

procedure John {
09      if (i > 0) then {
10              x = x + z; } }
        else {
11              y = x * y; } }
```

![figure-13](images/fig13.png)

**1. Generalized CFGBip by graph explosion**

In the first attempt to capture valid control flows, we embed a new instance of a graph for procedure P at each place where P is called, and hide the invalid control flow paths.

![figure-14](images/fig14.png)

We define NextBip, NextBip*, control flow path, AffectsBip and AffectsBip* in the same way as in Extension 2a for a single-call-only case.

**2. Generalized CFGBip with labeled edges**

Here is another approach to generalized CFGBip. We make graphs of procedures "aware" of who called them, so that the control can branch back to the caller once execution of a given procedure is completed.

```
procedure Bill {
01      x = 5;
02      call Mary;
03      y = x + 6;
04      call John;
05      z = x * y + 2; }

procedure Mary {
06      y = x * 3;
07      call John;
08      z = x + y; }

procedure John {
09      if (i > 0) then {
10              x = x + z; } }
        else {
11              y = x * y; } }
```

![figure-15](images/fig15.png)

As before, dashed arrows show Next relationship as defined in the handou, and solid arrows define inter-procedural Branch control flows. We label BranchIn and BranchBack links with line numbers of respective procedure calls that yield those links.

Notice that procedure John is called twice (lines 4 and 7).

Suppose we want to find all assignments a such that AffectsBip (1, a). We traverse CFG along Next links from line 1 as long as we do not hit a procedure call. Line 2 is "call Mary". We suspend traversal of CFG for procedure Bill and BranchIn to the first line of procedure Mary (line 6) and traverse control flow paths in procedure Mary to find assignments affected by assignment 1. We find that assignment 6 is affected. As procedure John is called in line 7, we BranchIn to the first line of procedure John. Exploring control flow paths in John, we find that assignments 10 and 11 are affected by assignment 1.

Because there is path 9, 11 in procedure John on which x is not modified, we BranchBack to procedure Mary (link labeled with 7) and continue analysis from line 8. We find that assignment 8 is affected by assignment 1.  Now we BranchBack to line 3 of procedure Bill and continue analysis. We find that assignment 3 is affected by assignment 1. Line 4 is "call John". We BranchIn to the first line of procedure John, repeat the same analysis and BranchBack to line 5 of procedure Bill (via link labeled 4). We find that assignment 5 is also affected by assignment 1 which completes analysis.

Of course we can optimize the above analysis by avoiding to revisit procedures in case the result of analysis is known to be the same as before.

**Definition 3: Labeled NextBip and NextBip\***

Definition of **NextBip** is the same as before, except that BranchIn and BranchBack links are labeled with line number of a procedure call that originated branching.

**CFGBip** is a control flow graph based on NextBip.

A **control flow path** (n<sub>1</sub>, …, n<sub>k</sub>) in CFGBip is the one in which NextBip (n<sub>i, n<sub>i+1</sub>)  and any traversed link BranchIn is followed by BranchBack with same label, with no other BranchBack links from the same procedure between them.

**NextBip*** (n<sub>1</sub>, n<sub>k</sub>) holds for any program lines such that there is a control flow path from n<sub>1</sub> to n<sub>k</sub>.

**Definition 4: AffectsBip**

Let a1 and a2 be two assignment statements such that a1 modifies value of variable v and a2 uses the value of variable v. **AffectsBip** (a1, a2) holds if there is a control flow path from a1 to a2 – i.e., NextBip*(a1, a2) – such that v is not modified in any assignment statement on that path (excluding a1 and a2).

**Definition 5: AffectsBip\***

**AffectsBip\*** (a<sub>1</sub>, a<sub>n</sub>) holds if

There is a chain of ai (1≤ i ≤n) such that **AffectsBip**(a<sub>i</sub>, a<sub>i+1</sub>) and there is a control flow path in CFGBip on which **NextBip\***(a<sub>i</sub>, a<sub>i+1</sub>) for (1≤ i ≤n-1)

Study the following example to see why **AffectsBip\*** cannot be defined simply as a transitive closure of **AffectsBip**:

```
procedure B {
01      call C;
02      call C;
03      call C; }

procedure C {
04      d = a;
05      a = b;
06      b = c;
07      c = d; }
```

Is AffectsBip* (7, 4) true or false? If we define **AffectsBip\*** simply as a transitive closure of **AffectsBip**, the answer should be true because AffectBip (7, 6) and AffectsBip (6, 5) and AffectsBip (5, 4).

**PQL queries with NextBip, NextBip\*, AffectsBip, and AffectsBip\***

We can allow the above relationships in PQL queries, along with all other relationships that we already have. These extensions will affect Design Extractor (to compute NextBip), Query Preprocessor (to validate queries with new relationships), and Query Evaluator.

Here are required extensions of PQL grammar:

relRef : ModifiesP | ModifiesS | UsesP | UsesS | Calls | CallsT | Parent | ParentT | Follows | FollowsT | Next | NextT | Affects | AffectsT | NextBip | NextBipT | AffectsBip | AffectsBipT

NextBip : ‘NextBip’ ‘(’ lineRef ‘,’ lineRef ‘)’

NextBipT : ‘NextBip*’ ‘(’ lineRef ‘,’ lineRef ‘)’

AffectsBip : ‘AffectsBip’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

AffectsBipT : ‘AffectsBip*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

**Hints**

1. When computing NextBip and building CFGBip, consider boarder cases such as shown in procedure P below:

```
procedure P {
01      call Q;
02      while (i > 0) {
03              call Q1; }
04      if (i > 0) then {
05              call Q2; }
        else {
06              call Q3; } }
```
2. When traversing CFGBip up and down to answer queries with AffectsBip, be sure that you consider only valid control flow paths.
