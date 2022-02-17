* [Introduction](#introduction)
* [Revision of the Prototype](#revision-of-the-prototype)
* [Iteration 2 Submission Instructions](#iteration-2-submission-instructions)
* 1\. [Suggested scope of implementation in Iteration 2](#1-suggested-scope-of-implementation-in-iteration-2)
  * 1.1 [Parsing source language SIMPLE](#11-parsing-source-language-simple)
  * 1.2 [PKB contents](#12-pkb-contents)
  * 1.3 [Query Processor](#13-query-processor)
  * 1.4 [Query Evaluator](#14-query-evaluator)
  * 1.5 [Extensions](#15-extensions)
  * 1.6 [Constraints](#16-constraints)
* 2\. [Report](#2-report)
* 3\. [Rough marking scheme](#3-rough-marking-scheme)
* [Iteration 3 Submission Instructions](#iteration-3-submission-instructions)
* 4\. [Scope of implementation in Iteration 3](#4-scope-of-implementation-in-iteration-3)
  * 4.1 [Challenges in Iteration 3](#41-challenges-in-iteration-3)
  <!--* 4.2 [Extensions](#42-extensions)-->
  * 4.2 [Constraints](#42-constraints)
* 5\. [Report](#5-report)
* 6\. [Rough marking scheme](#6-rough-marking-scheme)
* [Appendix A: Guidelines for Code Submission and Presentation for Iteration 3](#appendix-a-guidelines-for-code-submission-and-final-presentation)
  * [Code Submission](#code-submission)
  * [Final Presentation](#final-presentation)
* [Appendix B: Extension Definition](#appendix-b-extension-definition)

# Introduction

**Project Overview**

You have completed Iteration 1 (Prototype), which covers a subset of the basic SPA requirements. Before moving on to the next iteration, you should analyse the outcome and feedback of Iteration 1 carefully and think about how to revise your prototype and report in preparation for the subsequent iterations.

In Iterations 2 and 3, you are to extend the SPA system from the previous iteration until it covers the full (i.e., basic + advanced) set of SPA requirements as described in the Wiki page of full SPA Requirements. At the end of each iteration, your system should be fully operational and can be tested against (at least a subset of) the SPA requirements.

~~In addition, you are required to define and implement some extensions of the specification.~~

The scope provided in this document for each iteration can be adjusted. Please use the opportunity of weekly consultations to discuss your plans with your consultation tutor.

**Teamwork**

CS3203 is a team project and is evaluated as such. Different students may contribute in different ways, according to their skills, abilities, and project plans set by the whole team.  But all the students are expected to put similar effort into the project.

All the students in the team share equal responsibility for creating team spirit and making the teamwork as a whole. Should a problem arise, each student must be willing to work towards resolving the problem. Do not hesitate to ask your consultation tutor for mediation - in the past, almost all problems could be helped if addressed early. Each student should deliver work products according to the project plans set by the whole team.

_Reminder: Read this document ahead of approaching deadlines. Ask your lecturer or consultation tutor, should you have any queries._

# Revision of the Prototype

You have two development iterations in front of you, and SPA will get more complicated in time. What counts is that you succeed at the end, so set your priorities accordingly and adopt a long-term perspective.

Therefore, it is advisable for you to spend some time (e.g., roughly one week) revising the prototype to set up a firm foundation for the subsequent iterations. You do not have to implement any new functionality in this revision stage. Just clean, refine your design and implementation, improve design decisions.

Do not rush into extending your prototype immediately. You may need a different setup for a full-blown SPA. Assess your prototype in view of long-term development. **You may even decide to discard it and start anew.**

Here is a list of suggested activities for this revision stage:

1. Reflect on major decisions regarding how you organize the SPA program. Adopt a simple and practical solution of how SPA components (Parser, Design Extractor, or Query Evaluator) access data stored in the PKB

2. Revise your abstract APIs (if appropriate) and concrete APIs

3. Refactor your code base using iteration 1's code review feedback where appropriate.

4. Propose and compare at least two alternative design decisions for each of the following:

   &nbsp;&nbsp;&nbsp; a. Choice of the data representation for abstract syntax structure of SIMPLE program (e.g. AST)

   &nbsp;&nbsp;&nbsp; b. Choice of the representation for Modifies

   &nbsp;&nbsp;&nbsp; c. Strategies for Basic Query Evaluator (BQE) to process queries with multiple query clauses

   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. The data structure for storing intermediate results as BQE evaluates query clauses/conditions one by one.

   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ii. An algorithm to update the data structure storing intermediate results, as BQE evaluates query clauses/conditions.

* Remark: In BQE you do not consider optimizations by means of changing the evaluation order of query clauses/conditions.

# Iteration 2 

_Deadline_: **21 Mar (Week 10 Mon), 2pm**                      



# 1. Suggested implementation scope

In this iteration, your team should complete the [Basic SPA](link) and a *subset* of [Advanced SPA] (link) requirements.
The following subsections are some of the recommendations that your team can take.

## 1.1 Parsing source language SIMPLE

Implement parser to parse complete source language SIMPLE, according to the SIMPLE grammar rules as stated in [Section 2 of the Full SPA requirement](../wiki/Full-(Basic---Advanced)-SPA-requirements#2-source-language-simple).

## 1.2 PKB contents

* Follows, Parent
* Modifies, Uses (for all statements including procedure calls, as well as procedures)
* Calls, Next

## 1.3 Query Processor

* Implement Query Preprocessor to validate queries and build a query object. Write down the query validation rules and implement an appropriate approach for validation (e.g., table-driven validation).
* Implement **Basic Query Evaluator** (see [Section 1.4](#14-query-evaluator))
* Start planning the optimization strategies for Query Evaluator.

**The suggested scope of PQL for Iteration 2:**

Queries should allow tuple or BOOLEAN in the select clause.

Queries should involve multiple **such that, with,** and **pattern** clauses, with any number of **and** operators, such as:

**Select** s **such that** … **and** … **and** … **with** … **and** … **such that** … **and** … **with** … **and** … **and** …

Queries should involve the following relationships:

Follows, Follows\*, Parent, Parent\*

Modifies, Uses (for all statements including procedure calls, as well as procedures)

Calls, Calls\*

Next, Next\*

<br></br>

Lexical tokens:

LETTER: A-Z | a-z -- capital or small letter

DIGIT: 0-9

IDENT : LETTER ( LETTER | DIGIT )\*

NAME : LETTER ( LETTER | DIGIT )\*

INTEGER : DIGIT+

synonym : IDENT

stmtRef : synonym | ‘\_’ | INTEGER

entRef : synonym | ‘\_’ | ‘"’ IDENT ‘"’

lineRef : synonym | ‘\_’ | INTEGER

elem : synonym | attrRef

attrName : ‘procName’| ‘varName’ | ‘value’ | ‘stmt#’

design-entity : ‘stmt’ | ‘read’ | ‘print’ | ‘call’ | ‘while’ | ‘if’ | ‘assign’ | ‘variable’ | ‘constant’ |    

‘prog\_line’ | ‘procedure’

<br></br>

Grammar Rules:

select-cl : declaration\* ‘Select’ result-cl ( suchthat-cl | with-cl | pattern-cl )\*

declaration : design-entity synonym ( ‘,’ synonym )\* ‘;’

result-cl : tuple | ‘BOOLEAN’

tuple: elem | ‘\<’ elem ( ‘,’ elem )\* ‘\>’

with-cl : ‘with’ attrCond

suchthat-cl : ‘such that’ relCond

pattern-cl : ‘pattern’ patternCond

<br></br>

attrCond : attrCompare ( ‘and’ attrCompare )\*

attrCompare : ref ‘=’ ref

ref : ‘”’ IDENT ‘”’ | INTEGER | attrRef

attrRef : synonym ‘.’ attrName

<br></br>

relCond : relRef ( ‘and’ relRef )\*

relRef : ModifiesP | ModifiesS | UsesP | UsesS | Calls | CallsT | Parent | ParentT | Follows | FollowsT | Next | NextT |

ModifiesP : ‘Modifies’ ‘(’ entRef ‘,’ entRef ‘)’

ModifiesS : ‘Modifies’ ‘(’ stmtRef ‘,’ entRef ‘)’

UsesP : ‘Uses’ ‘(’ entRef ‘,’ entRef ‘)’

UsesS : ‘Uses’ ‘(’ stmtRef ‘,’ entRef ‘)’

// The first argument for Modifies and Uses cannot be ‘\_’ because it is unclear whether the ‘\_’ stands for a statement or a procedure.

Calls : ‘Calls’ ‘(’ entRef ‘,’ entRef ‘)’

CallsT : ‘Calls\*’ ‘(’ entRef ‘,’ entRef ‘)’

Parent : ‘Parent’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

ParentT : ‘Parent\*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

Follows : ‘Follows’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

FollowsT : ‘Follows\*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

Next : ‘Next’ ‘(’ lineRef ‘,’ lineRef ‘)’

NextT : ‘Next\*’ ‘(’ lineRef ‘,’ lineRef ‘)’

<br></br>

patternCond : pattern ( ‘and’ pattern )\*

pattern : assign | while | if

assign : syn-assign ‘(‘ entRef ‘,’ expression-spec ‘)’

// syn-assign must be of type ‘assign’.

expression-spec :  ‘"‘ expr’"’ | ‘\_’ ‘"’ expr ‘"’ ‘\_’ | ‘\_’

expr: expr ‘+’ term | expr ‘-’ term | term

term: term ‘\*’ factor | term ‘/’ factor | term ‘%’ factor | factor

factor: var\_name | const\_value | ‘(’ expr ‘)’

var\_name: NAME

const\_value : INTEGER

if : syn-if ‘(’ entRef ‘,’ ‘\_’ ‘,’ ‘\_’ ‘)’

// syn-if must be of type ‘if’

while : syn-while ‘(’ entRef ‘,’ ‘\_’ ‘)’

// syn-while must be of type ‘while’

## 1.4 Query Evaluator

Start by designing the best possible Basic Query Evaluator (BQE) that can correctly evaluate any query without optimizations. A query involving many relationships must be evaluated incrementally, in steps. In the design of BQE, pay attention to computing and representing intermediate query results.

Work out a strategy for Basic Query Evaluator to evaluate queries with multiple conditions.

Consider optimization strategies. BQE should be prepared to employ various optimization strategies such as re-arranging the order in which to evaluate relationships in a query and many others. You will have to experiment with various optimization strategies and that is why it is important that different optimization strategies can be plugged-into your BQE. BQE should not depend on any specific optimization strategy but easily work with any optimization strategy you can think of.

You can cache intermediate query results as you evaluate the query. But you cannot cache across queries, i.e., you should not use cached results computed in one query to evaluate another query.

The two main factors that have to do with effective query evaluation are (i) the size of the intermediate result and (ii) the evaluation time. Optimizations should reduce the size of the intermediate result and/or the evaluation time. Changing the order in which you evaluate relationships in a query, as well as extra information about the source program may help you evaluate queries in a more effective way. Assess various optimizations analytically before you implement them.

## 1.5 Extensions

Students have to propose and formally define extensions of SPA. You are free to extend any part of the specification (SIMPLE source code, design abstractions, PQL specification) and/or the GUI. An example of an extension of the specification can be found at the end of this document in [Appendix B](#appendix-b-extension-definition). Note that this example is rather complex. You are not expected to propose similarly complex extensions. As for the GUI, possible extensions include (but are not limited to) the display of information about the design entities, query history, and execution of the source program.

The proposal for such an extension should be discussed with the consultation tutor before the submission. The proposed extension should be defined and explained in **Iteration 2**. It does not require implementation by the team.

Note that the complexity of the proposed extension might vary from team to team. Your consultation tutor will advise you regarding the complexity of your extension. Different complexities will translate into a different number of marks awarded to the team (in Iteration 2).

## 1.6 Constraints
Your solution must be scalable, therefore pre-computing Next*, Affects and Affects* for all program statements and storing it is not acceptable. Design efficient algorithms to compute Next*, Affects and Affects* on demand, during query evaluation.

The on-demand computation can be cached during the evaluation of a single query. However, caching across queries is NOT allowed.

# 2. Report

Structure your report as described in [Project Report Template](../raw/main/report-template/report-template.docx).

Your report should describe your whole project. It should be complete and standalone. You can repeat information from the iteration-1 draft report. (We will NOT check your previous draft report for information.)

However, avoid repeating material contained in the Wiki page. If necessary, simply make a reference to the specific section of the Wiki page.

Integrate the new parts organically into the report and condense the existing parts. Do not forget to include the write-up on the extensions, and an updated set of APIs for PKB for all the implemented features.

# 3. Rough marking scheme

Iteration 2 accounts for **10%** of the final grade.

The maximum mark for Iteration 2 is **50** marks: **20** from the write-up on the main system, **5** from the write-up on the extensions, and **25** from oral presentation.

However, issues identified through the demo may lead to a deduction of up to **5** marks.

(Weightage is subject to change without prior notice.)

## 3.1 Report

The reports are marked based on the description given in the [Project Report Template](../raw/main/report-template/report-template.docx).

## 3.2 Demo

During the demo, your team is evaluated based on whether there is sufficient evidence that your team has done proper testing on the implemented features, and whether those features are working properly according to your test cases.

Teams that are not ready to do the demo may request to postpone it to the subsequent week. In this case, an additional deduction of 2 marks will be applied regardless of the outcome of the demo.

## 3.3 Oral Presentation

During the oral presentation, the student should present design of the SPA (own) component developed, including details such as data structure and/or algorithm, testing, and component’s interactions with other SPA components. (If the main contribution of the student is on system testing and / or report writing, the student can present details on those tasks instead.)

Note: Each student is graded **individually** for this component.

## 3.4 Additional Notes

* Once again, the marking process is not mark-for-mark but ranking-based.
* There will be no individual penalty / bonus for this Iteration. Nevertheless, please report to the teaching team as soon as possible if someone in the team is making very little contributions. Do take note it is important to work things out with these members so that they could catch up on contributions. Otherwise, the whole team might suffer (e.g., internal conflicts, lack of manpower).
* If you need another code review similar to Iteration 1, please contact your consultation tutor. It will be counted towards your marks for Iteration 3 so please remember to address the comments by then.

# 4. Submission

1. **Report**: Create a PDF file, named **Team\<XX\>.pdf**, where \<XX\> is your team number. The PDF file should include **the team number**, as well as **the full names, and student number of the team members.**
2. Submit Report to LumiNUS -> Files -> Student Submission -> Iteration 2.
3. Each team should submit only **one** copy of the report. For multiple submissions received from the same team, we will mark the most recent one.
4. You are strongly advised to **carefully read all sections** of this document to understand the requirements. When in doubt, contact the teaching team as soon as possible for clarifications.
5. Demonstrate your solution during the consultation in Week 10. You should use your own test cases during the demonstration. The test cases should illustrate the features you have added to the prototype, such as the ones related to procedures and with clauses.
6. You are to give an oral presentation in Week 10. This presentation will be SE-focused.
7. The latest commit tagged as `iter2` before the deadline in your repository will be reviewed and the comments will be sent to you.
8. This iteration accounts for **10%** of the final grade. See [Section 3](#3-rough-marking-scheme) for the rough marking scheme.

**Late Submission Policy:**

* Penalty for **report** submission within 24 hours after the deadline: 5 points (out of 25)
* We will **not** accept your report after **22 Mar (Week 10 Tue), 2pm**.

# Iteration 3 Submission Instructions

Submission Deadline_: **11 Apr (Week 13 Mon), 2pm**



# 4. Scope of implementation in Iteration 3

Full SPA requirements as described in the [Full SPA requirement](../wiki/Full-(Basic---Advanced)-SPA-requirements).

(Note: Your priority for this iteration should be on completing the full SPA requirements. You should consider implementing extensions only if you have sufficient time and manpower to spare. Please discuss with your consultation tutor and formulate your plan accordingly.)

## 4.1 Challenges in Iteration 3

* Affects and Affects\*,
* Query evaluation optimization strategies,
* System testing for your full SPA
* Extensions

<!--
## 4.2 Extensions

Students should implement and test in Iteration 3 the extensions of the SPA proposed in [Appendix B](#appendix-b-extension-definition), and **not the extension that the team proposed** in Iteration 2 report. Present the details in the report, and submit your code and test cases together with Iteration 3 of the SPA.

Once the extension is implemented, your system should still follow (and work accordingly) to the main specification of the SPA. **Extensions should only add functionalities, not change functionalities.**
-->
## 4.2 Constraints
Your solution must be scalable, therefore pre-computing Next\*, Affects and Affects\* for all program statements and storing it is not acceptable. Design efficient algorithms to compute Next\*, Affects and Affects\* on demand, during query evaluation.

The on-demand computation can be cached during the evaluation of a single query. However, caching across queries is NOT allowed.

# 5. Report

Structure your report as described in [Project Report Template](../raw/main/report-template/report-template.docx).

It is important to make your report clear and readable. Make it as concise as possible, but also complete. Use good examples to illustrate your design.

Emphasize in the report whatever you think is a strong point in your project that may affect your grade (e.g., design solutions to the challenges in Iteration 3, well-thought-out design decisions, extensive system testing, and extensions). Be brief about things that we already know well.

Your report should describe your whole project. You can repeat some information from previous reports so that your report is complete and standalone. (We will NOT check the past reports for information).

However, avoid repeating material contained in the Wiki page. If necessary, simply make a reference to the specific section of the page.

Do not forget to update the write-up on the extensions and the documentation for the PKB APIs.

# 6. Rough marking scheme

Iteration 3 accounts for **45%** of the final grade.

The maximum mark for Iteration 3 is **45** marks: **20** from AutoTester Evaluation (correctness), **10** from Report & Presentation, **10** from software engineering practices and **5** from efficiency.


**(Updated on 22 Oct 2021)**
Through the evaluation process for Iteration 2, we noticed that certain teams have blatant violations of SE principles in their code.

One example of such is that some teams have written their PKB tables by duplicating the same code many times instead of using inheritance properly.

Given the fact that CS3203 is an SE module, any teams found to have such violations in the code will be subjected to a penalty of up to 15 marks out (of 45 marks) in Iteration 3.
-->

(Weightage is subject to change without prior notice.)

## 6.1 AutoTester Evaluation

All submissions are evaluated by AutoTester with a long (~500 lines) and complicated source program with ~500 (mostly valid) queries. Each query should be completed under *5000ms*.

The failed test cases are analyzed in the same way as Iteration 1.

## 6.2 Report

The reports are marked based on the same criteria as Iteration 2.

## 6.3 Presentation

The presentations are evaluated based on content (e.g., introduction, component-specific design and design decisions, testing) and style (e.g., presence, eye contact, look & feel of the slides, teamwork).

## 6.4 Code Review

Your code base is evaluated with the same rubric as Iteration 1. Major violation and long running violation (i.e. issue identified in iteration 1 but still persists in iteration 3) will carry heavier penalty.

## 6.5 Efficiency

This is a *new evaluation category* that looks at optimization of your SPA system. The key idea is to award careful implementation of optimization strategy, while balancing the different trade-offs. 

We will capture the 3 efficiency metrics: query evaluation time, pre-computation time and total memory usage of your SPA system. For each metric, the performance of the whole class is ranked and grouped into 4 ratings (Amazing, Good, Decent, Meh) with corresponding marks of (4, 2, 1, 0) respectively. Your efficiency score is then computed as min( sum of performance of 3 metrics, 5). For example, if your team received (Good), (Decent), (Meh) rating for  query evaluation time, pre-computation time and total memory usage respectively, you will get 2 + 1 + 0 = 3 marks out of 5 for efficiency. 

The evaluation is designed to encourage a strong performance in one category and decent performance in others. Note that the *tentative* distribution of the rating is (15%, 40%, 35%, 10%), i.e. top 15% will receive an "Amazing" rating, while the bottom 10% received a "meh". This distribution *will be adjusted based on the actual performance of the class*.

Also, to discourage "premature optimization" at the expense of functionality, your team will only be considered for efficiency *if your SPA get 75% or more of the queries correct*. Again, please note that the threshold of 75% is *tentative* and will be adjusted with the cohort performance.

<!--## 6.5 Extensions

The extensions are evaluated based on the correctness of the implementation, testing, and the quality of the write-up in the report.
You can only implement the extension based on [Appendix B: Extension Definition](#appendix-b-extension-definition).-->

## 6.5 Additional Notes

* The marking process is not mark-for-mark but ranking-based.
* Individual penalty/bonus is possible if someone in the team is making very little / a lot of contributions. Please let the teaching team know about such cases through the Peer Review which will be open right after the deadline. We will arrange a meeting with your team to discuss such matters.

# 7. Submission:

1. **Code**: There should be a folder named **Code\<XX\>**, where \<XX\> is your team number. It should contain a README file which should include **the team number**, as well as **the full names, email addresses of the team members.** (We may need to contact you during testing.) It should also contain a Visual Studio 2019 Solution with all your code (integrated with AutoTester) that we will build, run and test. Include here the code for the extensions.
2. **Test Cases**: There should be a folder named "Tests\<XX\>", where \<XX\> is your team number. It should contain all your system acceptance test cases for at least **THREE** SIMPLE programs. For each SIMPLE program, the test cases should cover full (basic + advanced) SPA requirements.
3. Both the Code and Test Cases folders should be in another folder named **Team\<XX\>**.
4. Tag the commit with the folder mentioned above in your repo as `iter3` before the deadline. Detailed guidelines for Code Submission are given in [**Appendix A**](#appendix-a-guidelines-for-code-submission-and-final-presentation).
5. **Report**: Create a PDF file, named Team\<XX\>.pdf, where \<XX\> is your team number. The PDF file should include **the team number**, as well as **the full names, and student number of the team members. **Submit the PDF file via LumiNUS: **LumiNUS -> CS3203 -> Files -> Student Submission -> Iteration 3 (Report)**.
6. Each team should make only one code submission and one report submission. For multiple submissions received from the same team, we will mark the most recent one.
7. Your code submission will be reviewed and graded. The grade for this code review counts towards the final grade.
8. You are required to give a final presentation after the Iteration 3 submission. See [**Appendix A**](#appendix-a-guidelines-for-code-submission-and-final-presentation) for guidelines. A schedule will be posted in LumiNUS one week before.
9. This iteration accounts for 45% of the final grade. See [**Section 6**](#6-rough-marking-scheme) below for details.

**Late Submission Policy:**

* Penalty for **code** submission within 24 hours after the deadline: up to 6 points (~13% out of 45 points)
* We will **not** accept your code after **12 Apr (Week 13 Tue), 2pm**. If you do not submit by then, **your score for Iteration 3 will be 0**.
* Penalty for **report** submission within 24 hours after the deadline: up to 3 points (~7% out of 45 points)
* We will **not** accept your report after **12 Apr (Week 13 Tue), 2pm**. If you do not submit by then, **your score for Iteration 3 will be 0**.

# Appendix A: Guidelines for Code Submission and Final Presentation

## Code Submission
For your convenience (optional, not mandatory), we have provided a python script that will perform some (not all) of the submission requirements. The python script and its accompanying instructions are as described in the Appendix B of [the project requirements for Iteration 1](../wiki/Project-Iteration-1). Nonetheless, you are responsible for ensuring that your submission adheres to the guidelines.

## How to submit

> TLDR; You are to tag the commits that you wish to submit with the following (case sensitive tags):
>
> * Iteration 1: `iter1`
> * Iteration 2: `iter2`
> * Iteration 3: `iter3`
>
> *The commit that is tagged must be committed to the remote repository before the deadline.*

In order to tag your commits, you need to identify the commit hash for the particular commit that you wish to submit. The particular version of your code will be used for grading. Firstly, your team will have to identify the commit hash to submit.

1. Add, commit and push all of your changes to your team's Github repository. Make sure the commit that you want to submit is committed to Github *before* the deadline.
1. Select the version of code you wish to submit, using either of the following methods:
    1. Navigate using Github
        1. Go to your Github repository using your browser.
        2. Click on the `commits` on the bottom of the green `Code` button.
        3. Identify the commit with the <commit hash> that you want to use for submission, you can click on the copy icon to copy the `<commit hash>`
    1. Navigate using command line
        1. Navigate your git history using `git log` and identify the commit with the <commit hash> that you want to use for submission.
        2. Change to the commit using `git checkout <commit hash>`
1. Verify your source version using the browser using the link: `https://github.com/nus-cs3203/<repository name>/tree/<commit hash>` to view the repository for that particular version.
1. Tag your commit `iter1` for Iteration 1, `iter2` for Iteration 2 and so on, by using either of the approaches:
    1. Github, Right navigation bar, Create a new release and use the <commit hash> instead of a branch to select the particular commit, and fill in all of the required information. You are not required to include your binary. You may go to `https://github.com/nus-cs3203/<repository name>/releases/new` directly.
    2. Tag using command line, see [https://git-scm.com/book/en/v2/Git-Basics-Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging).
        1. Make sure you are on the correct version using `git checkout <commit hash>`
        1. Tag the commit `git tag <iter tag>`, e.g. for iteration 2, `git tag iter2`
        1. Push the tag to remote repository `git push origin <iter tag>`, e.g. for iteration 2, `git push origin iter2`

Once the commit is tagged, your submission is complete.
You can verify the files that you have submitted by running the following command, we will be using this command to download your submission, you can test using the following command (assumes you have set up the ssh-key authentication properly, see [Github Docs](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)):

```
git clone --depth 1 --branch <iter tag> git@github.com:nus-cs3203/<repository name>.git
```

## What to submit

You *must* minimally include the following inside your repository:

1. **README.md**: Please include all of the necessary information: target environment, team members contact details and additional build instructions.

1. **Team\<XX\>**:

    1. **Tests\<XX\>**: Folder containing at least THREE test cases (please put the test cases directly inside this folder, ie. flat folder structure only), written in AutoTester format. Each test case should be a pair of files: SIMPLE program and its corresponding query file, as described below. You should be able to run Autotester using these files as arguments, ie: Executing with the following parameters `<TEST-DESCRIPTION>_source.txt <TEST-DESCRIPTION>_queries.txt out.xml` for all `<TEST-DESCRIPTION>`.

        1. **\<TEST-DESCRIPTION\>\_queries.txt**: Queries file that is written in the AutoTester format, each queries.txt includes comprehensive testing for each type of query condition (at least 3 for Follows, at least 3 for Modifies, etc…) and 10 queries for various combinations of query conditions (e.g., two for Follows + pattern, three for Modifies + pattern, etc.).

        2. **\<TEST-DESCRIPTION\>\_source.txt**: Source file for SIMPLE program, corresponding to the queries file.

    2. **Code\<XX\>**: solution folder containing (at least), please note structure will vary depending on the solution (spa-win or spa-cp) chosen:

        1. Source code of SPA.

        2. Required configuration files (and its additional project files and directories). The solution (and all projects included) should build without errors in the "Release" configuration.

    3. **bonus**: Folder to contain the code and tests for extra features implemented:
        1. **source**: Folder to contain the source code for the SPA with bonus features if it is different from the basic SPA.
        2. **README.md**: Readme with instructions on how to patch, compile and run your bonus SPA, and any other information we may need in order to test your bonus SPA, with test cases provided by you and our own test cases.
        3. **Tests**: Folder to contain test cases in Autotester format (See point B).

## What not to submit

Please exclude any unnecessary files such as temporary files or binaries inside your repository (but not limited to below):

1. **.vs**: Temporary files generated by Visual Studio.
2. **.git**: Git files generated by git, containing your git history.
3. **Debug**: Debug binaries generated by building and linking the project.
4. **Release**: Release binaries generated by building and linking the project.

> **Important notes:**
>
> * We use **AutoTester** to test your submission. Ensure that your code is integrated and works correctly with AutoTester.
> * We will test your implementation with a set of SIMPLE source codes and PQL queries. Failed test cases will be discussed at your first consultation after the submission.
> * Please use the **sample SIMPLE code** from the [Downloads](Downloads) page to verify that your parser will be able to parse our test cases. Also, note that the source code and queries are **case-sensitive**, so check that your SPA accepts and computes results according to correct casing (see AutoTester examples). In case we cannot compile your code or run SPA at all, we will contact you so that you can fix the problem. For that, please do not forget to include your contact information (see above) and be available after submission.
> * If the SPA does not return an answer for a PQL query after **5,000ms**, we assume an 'infinite loop' situation and the test case is considered failed.

## Final Presentation

Each team will be allocated to a 45-minute time slot. All team members must be present for the presentation at the allocated time slot. All presentations are private (i.e., you are not allowed to attend the presentation of another team).

The flow of the presentation is as follows:

* Presentation: 20 minutes
* Q & A: 10 minutes
* Discussion of failed cases: 15 minutes

What to cover during the presentation:

* How did you plan the development process?
* What features have you implemented? Any bonus features?
* What is the architecture of your system?
* Any achievements that you feel are important and that make your project special? Any solutions or approach that you think is unique and/or beneficial? Illustrate your points with examples.
* How did you test your system to ensure its correctness/efficiency?
* Any software engineering principles/practices that you have followed?
* Do NOT present things we already know from the Wiki page (e.g., what is SPA). You do not need to explain the design of every single component unless there is something special you want to tell us.
* Basically, you should make use of the presentation to sell your SPA and convince us that your hard work this semester deserves a good grade. Therefore, concentrate mainly on your achievements and those special features of your SPA.

<!--
# Appendix B: Extension Definition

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
05      z = x \* y + 2; }

procedure Mary {
06      y = x \* 3;
07      call John;
08      z = x + y; }

procedure John {
09      if (i > 0) then {
10              x = x + z; } }
        else {
11              y = x \* y; } }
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
2. Introduce BranchIn and BranchBack control flows.
3. Remove control flow links between any node "call P" and the node to which control flow returns after the execution of procedure P has been completed.

For any program lines n<sub>1</sub> and n<sub>k</sub>, relationship NextBip (n<sub>1</sub>, n<sub>k</sub>) holds iff n<sub>k</sub> can be executed immediately after n<sub>1</sub> in some execution sequence according to CFGBip. That is:

There is a control flow link between n<sub>1</sub> and n<sub>k</sub> in the CFGBip

Or

There is a chain of nodes n<sub>1</sub> -> n<sub>2</sub> -> …-> n<sub>k-1</sub> -> n<sub>k</sub> linked by control flow links in CFGBip and n<sub>2</sub>, .., n<sub>k-1</sub> are dummy nodes

A **control flow path** (n<sub>1</sub>, …, n<sub>k</sub>) in CFGBip is the one in which NextBip (n<sub>i</sub>, n<sub>i+1</sub>).

**NextBip\*** (n<sub>1</sub>, n<sub>k</sub>) holds for any program lines such that there is a control flow path from n<sub>1</sub> to n<sub>k</sub>.

**Definition 2: AffectsBip**

Let a1 and a2 be two assignment statements such that a1 modifies value of variable v and a2 uses the value of variable v. **AffectsBip** (a1, a2) holds if there is a control flow path in CFGBip from a1 to a2, i.e., NextBip\*(a1, a2), such that v is not modified in any assignment statement on that path (excluding a1 and a2).

**_Extension b_: General case of CFGBip and AffectsBip**

Under single-call-only assumption, each procedure has at most one BranchIn link (when procedure is called) and one BranchBack link (when the execution of a procedure is completed). If we relax single-call-only assumption, then any procedure that is called many times will have many BranchIn and BranchBack links. These links must be properly traversed to properly capture control flows in a program. For example, path 3, 4, 9, 10, dummy, 8 in a graph below is not a valid control flow path.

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

We define NextBip, NextBip\*, control flow path, AffectsBip and AffectsBip\* in the same way as in Extension 2a for a single-call-only case.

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

As before, dashed arrows show Next relationship as defined in the SPA requirements, and solid arrows define inter-procedural Branch control flows. We label BranchIn and BranchBack links with line numbers of respective procedure calls that yield those links.

Notice that procedure John is called twice (lines 4 and 7).

Suppose we want to find all assignments a such that AffectsBip (1, a). We traverse CFG along Next links from line 1 as long as we do not hit a procedure call. Line 2 is "call Mary". We suspend traversal of CFG for procedure Bill and BranchIn to the first line of procedure Mary (line 6) and traverse control flow paths in procedure Mary to find assignments affected by assignment 1. We find that assignment 6 is affected. As procedure John is called in line 7, we BranchIn to the first line of procedure John. Exploring control flow paths in John, we find that assignments 10 and 11 are affected by assignment 1.

Because there is path 9, 11 in procedure John on which x is not modified, we BranchBack to procedure Mary (link labeled with 7) and continue analysis from line 8. We find that assignment 8 is affected by assignment 1.  Now we BranchBack to line 3 of procedure Bill and continue analysis. We find that assignment 3 is affected by assignment 1. Line 4 is "call John". We BranchIn to the first line of procedure John, repeat the same analysis, and BranchBack to line 5 of procedure Bill (via link labeled 4). We find that assignment 5 is also affected by assignment 1 which completes the analysis.

Of course, we can optimize the above analysis by avoiding to revisit procedures in case the result of the analysis is known to be the same as before.

**Definition 3: Labeled NextBip and NextBip\***

Definition of **NextBip** is the same as before, except that BranchIn and BranchBack links are labeled with line number of a procedure call that originated branching.

**CFGBip** is a control flow graph based on NextBip.

A **control flow path** (n<sub>1</sub>, …, n<sub>k</sub>) in CFGBip is the one in which NextBip (n<sub>i, n<sub>i+1</sub>)  and any traversed link BranchIn is followed by BranchBack with same label, with no other BranchBack links from the same procedure between them.

**NextBip\*** (n<sub>1</sub>, n<sub>k</sub>) holds for any program lines such that there is a control flow path from n<sub>1</sub> to n<sub>k</sub>.

**Definition 4: AffectsBip**

Let a1 and a2 be two assignment statements such that a1 modifies value of variable v and a2 uses the value of variable v. **AffectsBip** (a1, a2) holds if there is a control flow path from a1 to a2 – i.e., NextBip\*(a1, a2) – such that v is not modified in any assignment statement on that path (excluding a1 and a2).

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

Is AffectsBip\* (7, 4) true or false? If we define **AffectsBip\*** simply as a transitive closure of **AffectsBip**, the answer should be true because of AffectBip (7, 6) and AffectsBip (6, 5) and AffectsBip (5, 4).

**PQL queries with NextBip, NextBip\*, AffectsBip, and AffectsBip\***

We can allow the above relationships in PQL queries, along with all other relationships that we already have. These extensions will affect Design Extractor (to compute NextBip), Query Preprocessor (to validate queries with new relationships), and Query Evaluator.

Here are required extensions of PQL grammar:

relRef : ModifiesP | ModifiesS | UsesP | UsesS | Calls | CallsT | Parent | ParentT | Follows | FollowsT | Next | NextT | Affects | AffectsT | NextBip | NextBipT | AffectsBip | AffectsBipT

NextBip : ‘NextBip’ ‘(’ lineRef ‘,’ lineRef ‘)’

NextBipT : ‘NextBip\*’ ‘(’ lineRef ‘,’ lineRef ‘)’

AffectsBip : ‘AffectsBip’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

AffectsBipT : ‘AffectsBip\*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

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
-->
