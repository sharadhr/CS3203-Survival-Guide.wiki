* [Submission Instructions](#submission-instructions)
* 1\. [General requirements for SPA prototype](#1--general-requirements-for-spa-prototype)
* 2\. [The scope of prototype implementation](#2-the-scope-of-prototype-implementation)
    * 2.1 [Implement the (almost) full specification of SIMPLE:](#21-implement-the-almost-full-specification-of-simple)
    * 2.2 [PKB contents](#22-pkb-contents)
    * 2.3 [PQL queries and Query Processor for the prototype](#23-pql-queries-and-query-processor-for-the-prototype)
* 3\. [Discover and document abstract APIs for design abstractions](#3-discover-and-document-abstract-apis-for-design-abstractions)
* 4\. [Suggested iteration phases](#4-suggested-iteration-phases)
* 5\. [Testing your prototype](#5-testing-your-prototype)
* 6\. [Bonus points](#6-bonus-points)
* 7\. [A checklist of implementation issues](#7-a-checklist-of-implementation-issues)
    * 7.1 [SPA Source Processor and PKB](#71-spa-source-processor-and-pkb)
    * 7.2 [Query Processor](#72-query-processor)
    * 7.3 [User Interface](#73-user-interface)
* 8\. [Report](#8-report)
* 9\. [Rough marking scheme](#9-rough-marking-scheme)
    * 9.1 [AutoTester Evaluation](#91-autotester-evaluation)
    * 9.2 [Additional Notes](#92-additional-notes)
* [Appendix A: Guidelines for Code Submission](#appendix-a-guidelines-for-code-submission)
* [Appendix B: Running check-submission.py](#appendix-b-running-check-submissionpy)

# Submission Instructions

*Code Submission Deadline*: **21 Feb (Recess Mon), 2pm**<br/>
*Report Submission Deadline*: **28 Feb (Week 7 Mon), 2pm**

**Submission**:

1. **Code**: There should be a folder named **Code\<XX\>**, where \<XX\> is your team number. It should contain a README file which should include **the team number**, as well as **the full names, email addresses of the team members.** (We may need to contact you during testing.) It should also contain a Visual Studio 2019 Solution with all your code (integrated with AutoTester) that we will build, run and test. Include here the code for the extensions.

2. **Test Cases**: There should be a folder named "Tests\<XX\>", where \<XX\> is your team number. It should contain all your system acceptance test cases for at least **THREE** SIMPLE programs. For each SIMPLE program, the test cases should cover features implemented in Iteration 1.

3. Both the Code and Test Cases folders should be in another folder named **Team\<XX\>**.

4. Tag the commit with the folder mentioned above in your repo as `iter1` before the deadline. Detailed guidelines for Code Submission are given in [**Appendix A**](#appendix-a-guidelines-for-code-submission).

5. **Report**: Create a PDF file, named Team\<XX\>.pdf, where \<XX\> is your team number. The PDF file should include **the team number**, as well as **the full names, and student number of the team members. **Submit the PDF file via LumiNUS: **LumiNUS -> CS3203 -> Files -> Student Submission -> Iteration 1 (Report)**.

6. Each team should submit only **one** copy of the code and the report. For multiple submissions received from the same team, we will mark the most recent one.

7. You are strongly advised to **carefully read all sections** of this document to understand the requirements. When in doubt, contact the teaching team as soon as possible for clarifications.

8. This iteration accounts for 15% of the final grade. See [**Section 9**](#9-rough-marking-scheme) for the rough marking scheme.

**Late Submission Policy:**
* Penalty for **code** submission within 24 hours after the deadline: 20% of the maximum score (i.e. 3% of your module grade).

* We will **not** accept your code after **22 Feb (Recess Tue), 2pm**. If you do not submit by then, your score for Iteration 1 will be 0.

* Penalty for **report** submission within 24 hours after the deadline: 10% of the maximum score (i.e. 1.5% of your module grade).

* We will **not** accept your report after **1 Mar (Week 7 Tue), 2pm**. If you do not submit by then, your score for Iteration 1 will be 0.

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

Design abstractions: Follows/Follows\*, Parent/Parent\*, Modifies (for statements) and Uses (for statements).

Others: You may use any data structures that you find useful in implementing SPA. Implementations that do not contain an AST are acceptable, as long as all design abstractions and pattern matching are stored and computed correctly.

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

Refer to [project report template appendix](../raw/main/report-template/report-template.docx).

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

You can make use of [sample weekly sprints](../raw/main/sample-weekly-sprints/sample-weekly-sprints-iteration1.docx) to help plan your iteration phases.

# 5. Testing your prototype

We will test your SPA at the end of the project using **AutoTester**. Plan for testing (and other quality controls such as reviews), and let quality control be an integral part of your implementation approach.

* Plan to spend 1/3 of your effort on testing.
* Store your test cases so that you can replay them as needed. Use **AutoTester** for regression testing (automatically replaying system tests).
* Test your parser on a variety of SIMPLE sources.
* Write system acceptance tests before you start development of the SPA prototype. Your SPA prototype should pass these system acceptance tests at the end of the term.
* Test each type of query conditions (g., Follows, Modifies and pattern) and various combinations of query conditions (e.g., Follows + pattern and Modifies + pattern) that are allowed in the prototype.
* Write unit tests as soon as you start writing code. Some tests may be written even before you write code, based on the given requirements.

# 6. Bonus points

Be sure that you implement well-tested basic functionality of the prototype before you attempt any extension for bonus points.
If you wish to earn bonus points, you are encouraged to implement the [full BasicSPA requirements](Basic-SPA-Requirements).

Discuss your ideas for bonus points with your consultation tutor before starting to work on them.

# 7. A checklist of implementation issues

This section is not a sequence of development activities. It is a checklist of issues you should address, for your reference only.

## 7.1 SPA Source Processor and PKB

* Parser for the required set of SIMPLE.
    1. The predictive (recursive descent, top-down) parser is the simplest solution for the prototype.
    2. When your parser encounters the first error in the source program, it should print meaningful error messages and terminate parser execution. Query evaluation should not be allowed.
        * Note: Production parsers perform error recovery which allows them to continue parsing after finding an error. Your parser does not have to do error recovery.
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
* Split Query Processor into Query Pre-processor and Query Evaluator.
* Query Pre-processor parses and validates each query, and then generates an internal representation (e.g., a query tree) for the query. Implement Query Pre-processor in a similar way as the parser for SIMPLE.
* Query Evaluator receives the internal representation of the query and evaluates it, consulting PKB when necessary.

## 7.3 User Interface

There is no need to extend the given GUI or implement your own GUI yet. Focus on developing and testing your SPA functionality.

# 8. Report

Follow the [Project Report Template](../raw/main/report-template/report-template.docx).

Avoid repeating material contained in the Handout. If necessary, simply make a reference to the specific section of the Handout.

The report will be reviewed by your tutor so you can perfect your report in subsequent iterations.

# 9. Rough marking scheme

Iteration 1 accounts for **15%** of the final grade.

<!--The maximum mark for Iteration 1 is **100** marks from AutoTester Evaluation.-->

However, submitting a report with insufficient quality will result in a deduction in Iteration 1 (on top of the late submission penalty if any). A quality report should have all the report sections being filled up as required with a decent amount of effort.

(Weightage is subjected to change without prior notice.)

## 9.1 AutoTester Evaluation

All submissions are evaluated by AutoTester with a short (< 100 lines) but complicated source program and ~450 (mostly valid) queries.

The failed test cases will be analyzed to identify the number of unique errors and determine the severity of the errors. For example, if a system outputs an extra punctuation in the output, which causes multiple test cases to fail, it is still counted as one minor error since it is just an output (but not logical) issue. In contrast, if a system goes into an infinite loop for a particular type of queries due to a logical issue, it is counted as one major error.

## 9.2 Additional Notes

* The marking process is not mark-for-mark but ranking-based. In other words, having 1 unique minor error from AutoTester Evaluation or 1 piece of information missing from the report does not directly cause a certain number of marks to be deducted. Instead, the issues identified will be used to rank the submissions and the marks will be derived from the ranking. The teaching team will make sure that all submissions are evaluated in a consistent and fair manner.
* Individual penalty / bonus is possible if someone in the team is making very little / a lot of contributions. Please let the teaching team know about such cases through the Peer Review which will be open right after the deadline. We will arrange a meeting with your team to discuss about such matters.
* Code Review will be conducted on your system and the comments will be sent to you. It will be counted towards your marks for Iteration 3 so please remember to address the comments by then.

# Appendix A: Guidelines for Code Submission

For your convenience (optional, not mandatory), we have provided a python script which will perform some (not all) of the submission requirements. The python script and its accompanying instructions are as described in [Appendix B](#appendix-b-running-check-submissionpy). Nonetheless, you are responsible for ensuring that your submission adheres to the guidelines.

## How to submit

> TLDR; You are to tag the commits that you wish to submit with the following (case sensitive tags):
>
> * Iteration 1: `iter1`
> * Iteration 2: `iter2`
> * Iteration 3: `iter3`
>
> *The commit that is tagged must be committed to the remote repository before the deadline.*

In order to tag your commits, you need to identify the commit hash for the particular commit that you wish to submit. The particular version of your code will be used for grading. Firstly, your team will have to identify the commit hash to submit.

1. Add, commit and push all of your changes to your team's GitHub repository. Make sure the commit that you want to submit is committed to Github *before* the deadline.
1. Select the version of code you wish to submit, using either of the following methods:
    1. Navigate using GitHub
        1. Go to your GitHub repository using your browser.
        2. Click on the `commits` on the bottom of the green `Code` button.
        3. Identify the commit with the <commit hash> that you want to use for submission, you can click on the copy icon to copy the `<commit hash>`
    1. Navigate using command line
        1. Navigate your git history using `git log` and identify the commit with the <commit hash> that you want to use for submission.
        2. Change to the commit using `git checkout <commit hash>`
1. Verify your source version using the browser using the link: `https://github.com/nus-cs3203/<repository name>/tree/<commit hash>` to view the repository for that particular version.
1. Tag your commit `iter1` for Iteration 1, `iter2` for Iteration 2 and so on, by using either of the approaches:
    1. GitHub, Right navigation bar, Create a new release and use the <commit hash> instead of a branch to select the particular commit, and fill in all of the required information. You are not required to include your binary. You may go to `https://github.com/nus-cs3203/<repository name>/releases/new` directly.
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

# Appendix B: Running check-submission.py

You may wish (optional, not mandatory) to run a python script to check if your submission adhered to the basic requirements of our guidelines. It will check for existence of certain required items and check of non-existence of certain excluded items according to out guidelines.  This is a tool to help you check your submission and you are still responsible for your submission.  

**Installing and setup:**

* The script `check-submission.py` is included inside your repository.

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
