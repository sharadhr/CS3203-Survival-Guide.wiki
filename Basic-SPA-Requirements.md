* 1\. [Motivation](#1-motivation)
    * 1.1\. [What is a SPA and how is it used?](#11-what-is-a-SPA-and-how-is-it-used)
    * 1.2\. [How does a SPA work?](#12-how-does-a-spa-work)
* 2\. [Source Language SIMPLE](#2-source-language-simple)
    * 2.1\. [SIMPLE Language Rules](#21-simple-language-rules)
    * 2.2\. [Statement Numbers](#22-statement-numbers)
    * 2.3\. [Syntax Grammar of SIMPLE](#23-syntax-grammar-of-simple)
        * 2.3.1\. [Concrete Syntax Grammar (CSG) for SIMPLE](#231-concrete-syntax-grammar-csg-for-simple)
        * 2.3.2\. [Abstract Syntax Grammar (ASG) for SIMPLE](#232-abstract-syntax-grammar-asg-for-simple)
* 3\. [Types of Information Stored in PKB](#3-types-of-information-stored-in-pkb)
    * 3.1\. [Abstract Syntax Tree (AST) for SIMPLE programs](#31-abstract-syntax-tree-ast-for-simple-programs)
    * 3.2\. [Control Flow Graph](#32-control-flow-graph)
    * 3.3\. [Program Design Entities](#33-program-design-entities)
    * 3.4\. [Program Design Abstractions](#34-program-design-abstractions)
        * 3.4.1\. [Basic Relationships](#341-basic-relationships)
            * a\. [Follows/Follows*](#a-followsfollows)
            * b\. [Parent/Parent*](#b-parentparent)
            * c\. [Uses](#c-uses)
            * d\. [Modifies](#d-modifies)
        * 3.4.2\. [Advanced Relationships](#342-advanced-relationships)
* 4\. [Query Language (PQL)](#4-query-language-pql)
    * 4.1\. [Basic Query Language](41-basic-query-language)
        * [Grammar of basic PQL:](#grammar-of-basic-pql)
        * a. [Queries with no such that and pattern clause](#a-queries-with-no-such-that-and-pattern-clause)
        * b. [Queries with one such that clause](#b-queries-with-one-such-that-clause)
        * c. [Queries with one pattern clause](#c-queries-with-one-pattern-clause)
        * d. [Queries with one pattern clause and one such that clause](#d-queries-with-one-pattern-and-such-that-clause)
    * 4.2\. [Advanced Query Language](#42-advanced-query-language)

# 1 Motivation

Some companies spend as much as 80% of software budgets on software maintenance. During software maintenance, programmers spend almost 50% of the time trying to understand a program. Therefore, methods and tools that can ease program understanding have a potential to substantially cut development costs.

During program maintenance, programmers often try to locate code relevant to the maintenance task in hand. Here are examples of questions programmers might ask to locate code of interest:

* I need to find code that implements salary computation rules!
* Where is variable ‘x’ modified? Where is it used?
* I need to find all statements with sub-expression x\*y+z
* Which statements affect value of ‘x’ at statement #120?
* Which statements can be affected if I modify statement #20?

To answer the above questions, a programmer may need to examine huge amount of code. Doing this by hand may be time consuming and error prone.

## 1.1 What is a SPA and how is it used?

A **Static Program Analyzer (SPA for short**) is an interactive tool that automatically answers queries about programs. In this project, we design and implement an SPA for SIMPLE source language.

The following scenario describes how an SPA is used by users:

1. John, a programmer, is given a task to fix an error in a program.
2. John feeds the program into SPA for automated analysis. The SPA parses a program into the internal representation stored in a Program Knowledge Base (PKB).
3. Now, John can start using SPA to help him find program statements that cause the crash. John repeatedly enters queries to the SPA. The SPA evaluates queries and displays results. John analyses query results and examines related sections of the program trying to locate the source of the error.
4. John finds program statement(s) responsible for an error. Now he is ready to modify the program to fix the error. Before that, John can ask the SPA more queries to examine a possible unwanted ripple effect of changes he intends to do.

From the users’ point of view, there are three actions that need to take place during static analysis: enter source program, enter query, and view query results.

## 1.2 How does a SPA work?

To answer program queries, the SPA must first analyze a source program and extract relevant [program design entities](#33-program-design-entities), [program design abstractions](#34-program-design-abstractions), [Abstract Syntax Tree (AST)](#31-abstract-syntax-tree-ast-for-simple-programs), and program [Control Flow Graph (CFG)](32-control-flow-graph) that are stored in a Program Knowledge Base (PKB). Secondly, the SPA must provide the user with means to ask questions about programs. These questions are written in a formal [Program Query Language (PQL)](#4-query-language-pql). SPA processes the PQL queries based on the information found in the PKB and returns the results to the user.

[Figure 1](#figure-1-components-of-a-static-program-analyzer) shows the main components of SPA. The users use the User Interface (UI) to enter a source program written in a simplified programming language called [SIMPLE](#2-source-language-simple). SPA Source Processor parses the source program according to the [syntax grammar](#23-Syntax-grammar-of-simple), extracts information, and stores it in PKB. These design abstractions include relationships (such as Calls, Modifies, Uses, etc.) defined for program design entities (such as procedure, statement, variable). Furthermore, the user inputs queries written in [PQL](#4-query-language-pql) using the SPA’s user interface. The queries are validated and evaluated by a Query Processing Subsystem(QP). To answer queries, QP makes use of the program design abstractions stored in the PKB in table form. Finally, the query results are displayed by the UI to the user.

###### Figure 1: Components of a Static Program Analyzer
![figure-1](images/fig1.png)

# 2 Source Language SIMPLE 

The static analysis is done on a simplified programming language called SIMPLE.  SIMPLE is designed for the purpose of experimenting with SPA techniques, not as a language for solving real programming problems. It is designed for the purpose of this project to allow students to complete the project in one semester. However, SIMPLE contains all the basic constructs of a programming language for writing meaningful programs. The name of a SIMPLE program is given by the name of the first procedure in the program text.

Several sample programs that can be written in SIMPLE are shown below:

##### Code 1: Compute average of three integer numbers in SIMPLE.
```
procedure computeAverage {

    read num1;
    read num2;
    read num3;

    sum = num1 + num2 + num3;
    ave = sum / 3;

    print ave;
}
```

##### Code 2: Print numbers in ascending order in SIMPLE.
```
procedure printAscending {
    read num1;
    read num2;
    noSwap = 0;

    if (num1 > num2) then {
      temp = num1;
      num1 = num2;
      num2 = temp;
    } else {
      noSwap = 1;
    }

    print num1;
    print num2;
    print noSwap;
}
```

##### Code 3: Compute the sum of the digits of an integer in SIMPLE.
```
procedure sumDigits {
    read number;
    sum = 0;
   
    while (number > 0) {
        digit = number % 10;
        sum = sum + digit;
        number = number / 10;
    }

    print sum;
}
```

##### Code 4: Program with multiple procedures in SIMPLE.

```
     procedure main {
01      flag = 0;
02      call computeCentroid;
03      call printResults;
     }
     procedure readPoint {
04        read x;
05        read y;
    }
    procedure printResults {
06        print flag;
07        print cenX;
08        print cenY;
09        print normSq;
    }
    procedure computeCentroid {
10        count = 0;
11        cenX = 0;
12        cenY = 0;
13        call readPoint;
14        while ((x != 0) && (y != 0)) {
15            count = count + 1;
16            cenX = cenX + x;
17            cenY = cenY + y;
18            call readPoint;
        }
19        if (count == 0) then {
20            flag = 1;
        } else {
21            cenX = cenX / count;
22            cenY = cenY / count;
        }
23        normSq = cenX \* cenX + cenY \* cenY;
    }
```

## 2.1 SIMPLE Language Rules

The following general rules apply for SIMPLE:

* A program consists of **one or more procedures**. Program execution starts by calling the first procedure.
* **Procedures**: non-empty list of statements, no parameters, no nesting, no recursion
* **Variables**: unique names, global scope, integer type, no declarations
* **Statements**: assignments, while loops, if-then-else statements, call statements, print,  read
* **Conditions**: Boolean expressions containing operators
* **Operators**: `+, -, *, /, %, <, >`, etc.
* No arrays, no pointers

Program statements are of the following types:

* Procedure call, e.g., `call readPoint;`
    * Call procedure by name
* Assignment, e.g., `x = 2;  x = a + 2 * b`;
    * Left hand side of the assignment is assigned with the expression on the right hand side. 
* While statement, e.g., `while  (i > 0) { … }`
    * Execute statements in the while body until the condition becomes false
* If statement, e.g.,  `if (i > 0) then { … }  else { … }`
    * If condition is true, execute “then” branch; otherwise execute “else” branch. The else-branch is mandatory.
* Read input, e.g., `read x;`
    * **Note that this is NOT to read the value from the variable.**
    * Read the value for a variable from standard input (console). It is similar to scanf and cin in C/C++. 
* Print output, e.g., `print x;`
    * Print statement outputs the value of a variable to standard output.

## 2.2 Statement Numbers

The statements in a SIMPLE program are indexed for easy referencing. The procedure definition does not receive an index. Furthermore, empty lines, “`else`" keywords on a line, curly brackets on a line do not receive an index. The first statement in the program located in the first procedure of the program is statement number 1 (stmt#1). The numbering continues from one procedure to the next. An example of how statements are numbered is shown in [Code 4](#code-4-program-with-multiple-procedures-in-simple) snippet. 

## 2.3 Syntax Grammar of SIMPLE

Once a SIMPLE program is entered through the user interface, the first step of the static program analysis is to parse the program. A program in SIMPLE is correct if it follows all the defined language rules. The rules are defined as a concrete syntax grammar (CSG) . CSG contains rules (or grammar productions) that are written using terminals and non-terminals. Keywords (terminals) are between apostrophes (e.g., ‘procedure’, ‘)’, ‘+’, ‘while’, ‘if’, etc.).  Non-terminals are in lower-casing (e.g. var\_name, term, expr, stmt\_list, etc).

For example, the grammar for SIMPLE starts with a non-terminal “program”. A program contains one or more procedures. Each procedure is defined using the terminal keyword ‘procedure’, followed by a procedure name (non-terminal proc\_name), followed by the keyword ‘{‘, followed by a statement list (non-terminal stmtLst), followed by ‘}’. Non-terminal stmtLst contains one or more statements (stmt), and stmt can be a read, print, call, while, if or assign statement.

### 2.3.1 Concrete Syntax Grammar (CSG) for SIMPLE


**Meta symbols:**

a\*     - repetition 0 or more times of a

a+        - repetition 1 or more times of a

a | b     - a or b

brackets ( and ) are used for grouping

<br></br>

**Lexical tokens:**

LETTER: A-Z | a-z -- capital or small letter

DIGIT: 0-9

NAME: LETTER (LETTER | DIGIT)\*  -- procedure names and variables are strings of letters, and digits, starting with a letter

INTEGER: DIGIT+  -- constants are sequences of digits

<br></br>

**Grammar rules:**

program: procedure+

procedure: ‘procedure’ proc\_name ‘{‘ stmtLst ‘}’

stmtLst: stmt+

stmt: read | print | call | while | if | assign

read: ‘read’ var\_name’;’

print: ‘print’ var\_name’;’

call: ‘call’ proc\_name ‘;’

while: ‘while’ ‘(’ cond\_expr ‘)’ ‘{‘ stmtLst ‘}’

if: ‘if’ ‘(’ cond\_expr ‘)’ ‘then’ ‘{‘ stmtLst ‘}’ ‘else’ ‘{‘ stmtLst ‘}’

assign: var\_name ‘=’ expr ‘;’

cond\_expr: rel\_expr | ‘!’ ‘(’ cond\_expr ‘)’ | ‘(’ cond\_expr ‘)’ ‘&&’ ‘(’ cond\_expr ‘)’ | ‘(’ cond\_expr ‘)’ ‘||’ ‘(’ cond\_expr ‘)’

rel\_expr: rel\_factor ‘>’ rel\_factor | rel\_factor ‘>=’ rel\_factor | rel\_factor ‘<’ rel\_factor | rel\_factor ‘<=’   rel\_factor | rel\_factor ‘==’ rel\_factor | rel\_factor ‘!=’ rel\_factor

rel\_factor: var\_name | const\_value | expr

expr: expr ‘+’ term | expr ‘-’ term | term

term: term ‘\*’ factor | term ‘/’ factor | term ‘%’ factor | factor

factor: var\_name | const\_value | ‘(’ expr ‘)’

var\_name, proc\_name: NAME

const\_value: INTEGER

<br></br>

**Additional rules that cannot be captured by the concrete syntax grammar follow:**
1. Two procedures with the same name is considered an error.
2. Call to a non-existing procedure produces an error
3. Recursive and cyclic calls are not allowed. For example, procedure A calls procedure B, procedure B calls C, and C calls A should not be accepted in a correct SIMPLE code. 

**Notes:**

1. SIMPLE is case-sensitive. The grammar shows the accepted casing for the keywords of the language. Due to case-sensitivity, variables “abc” and “Abc” are two different variables. 
2. Spaces (including multiple spaces, tabs, or no spaces) can be used freely in SIMPLE. For example, tokenizer should recognize three tokens ‘x’, ‘+’ and ‘y” in any of the following four character streams:
    * x+y,      x + y,   x +y
3. The statements are indexed starting from 1, according to 2.2, but the statement numbers are not part of the SIMPLE syntax.
4. Procedure names can be the same as variable names. 
5. Logical expressions may only appear as the conditions for while/if statements and they are fully bracketed.
6. Constants are sequences of digits. If more than one digit, the first digit cannot be 0
7. Print statements only print a single variable (followed by a new line).
8. Read statements read in an integer for a single variable.
9. There are no Boolean values (true / false) since it is not meaningful. Example: while (true) {…} is always an infinite loop since there is no break or return. To get the same behaviour, flag variables can be set as 1 or 0 with comparison.
10. Expressions are left-associative due to the following grammar rules:
    * expr: expr ‘+’ term | expr ‘-’ term | term
    * term: term ‘\*’ factor | term ‘/’ factor | term ‘%’ factor | factor
    * factor: var\_name | const\_value | ‘(’ expr ‘)’

A concrete syntax grammar defines the language and its vocabulary. However, sometimes you might need to use abstractions to define a language. In that case, the abstract syntax grammar defines the relationships among different abstractions in a language, without defining the exact vocabulary. For example, an expression (non-terminal expr) in the ASG of SIMPLE may be a plus, minus, times, div, or mod expression or a reference (non-terminal ref). There might be multiple concrete syntax grammars for the same abstract syntax grammar. 

### 2.3.2 Abstract Syntax Grammar (ASG) for SIMPLE

**Meta symbols:**

a+ means a list of 1 or more a’s; 

‘|’ means or

<br></br>

**Lexical tokens:**

LETTER: A-Z | a-z -- capital or small letter

DIGIT: 0-9

NAME: LETTER (LETTER | DIGIT)\* 

INTEGER: DIGIT+ 

<br></br>

**Grammar rules:**

program: procedure+

procedure: stmtLst

stmtLst: stmt+

stmt: read | print | call | while | if | assign

read, print: variable

while: cond\_expr stmtLst

if: cond\_expr  stmtLst stmtLst

assign: variable  expr

cond\_expr: rel\_expr | not | and | or

not: cond\_expr

and, or: cond\_expr cond\_expr

rel\_expr: gt | gte | lt | lte | eq | neq

gt, gte, lt, lte, eq, neq: rel\_factor rel\_factor

rel\_factor: variable | constant | expr

expr: plus | minus | times | div | mod | ref

plus, minus, times, div, mod: expr  expr

ref: variable | constant 

<br></br>

**Attributes and attribute value types:**

procedure.procName, call.procName, variable.varName, read.varName, print.varName: NAME

constant.value: INTEGER

stmt.stmt#, read.stmt#, print.stmt#, call.stmt#, while.stmt#, if.stmt#, assign.stmt#: INTEGER

# 3 Types of Information Stored in PKB

As mentioned in [Section 1.2](#12-how-does-a-spa-work), once SPA parses the program it populates the information in the Program Knowledge Base (PKB). The information in the PKB is structured using tables, control flow graph,  and/or [abstract syntax tree]((#31-abstract-syntax-tree-ast-for-simple-programs)). The tables store [program design abstractions](#34-program-design-abstractions) in the form of relationships (e.g., Follows, Modifies) between [program design entities](#33-program-design-entities) (e.g., statements, variables). The program design abstractions and entities are used to write queries in Program Query Language (PQL).

## 3.1 Abstract Syntax Tree (AST) for SIMPLE programs

In general, an abstract syntax tree (AST) is a tree representation of the abstract syntactic structure of source code written in a programming language. Each node of the tree denotes a construct occurring in the source code. The syntax is "abstract" in not representing every detail appearing in the real syntax. For instance, grouping parentheses are implicit in the tree structure, and a syntactic construct like an if-condition-then expression is denoted by means of a single node with two branches.

Core requirements when representing information in the AST include the following:

* The order of executable statements must be explicitly represented and well defined.
* Left and right components of binary operations must be stored and correctly identified.
* Identifiers and their assigned values must be stored for assignment statements.

AST is a schematic representation in the format of a tree of the SIMPLE program. The nodes typically correspond with the non-terminals of the [syntax grammar](#23-syntax-grammar-of-simple) (procedure, assign, if, while, plus, etc). The directed edges appear for each grammar rule (production). 

[Figure 2](#figure-2-ast-fragment-of-a-while-loop) shows a simplified representation of an AST for the while statement in the following code fragment:

```
while (i > 0) {

    x = x + z * 5;

    z  = 2;

    if (x > 0) then {…} else {…}

}
```

###### Figure 2: AST fragment of a while loop
![figure-2](images/fig2.png)

Formally, AST nodes are labeled with values (procedure/variable names, constants - placed before ‘:’) and syntactic types (placed after ‘:’). For example, node readPoint:call represents a call to the procedure readPoint, and cenX:variable a node representing variable cenX. [Figure 3](#figure-3-full-ast-for-program-main-in-simple-code-4-example) shows a full AST for program Main in [Code 4](#code-4-program-with-multiple-procedures-in-simple) example.

###### Figure 3: Full AST for program Main in SIMPLE [Code 4](#code-4-program-with-multiple-procedures-in-simple) example. 
![figure-3](images/fig3.png)

The graphical representation is flexible, as long as nodes of the tree are correct and the links in the tree match the SIMPLE program. For example, you may simplify the representation of a :plus node to a simple “+” sign in AST that correctly connects with the other elements of the assignment. [Figure 4](#figure-4-example-asts-for-expressions) shows a few ASTs for expressions containing plus and times operations in simplified representation. Note again that expressions are left-associative (see AST for “x+y+z” below).   

###### Figure 4: Example ASTs for expressions 
![figure-4](images/fig4.png)

Observe that the AST is built strictly according to abstract syntax grammar rules for SIMPLE. Each non-leaf node corresponds to a syntactic type on the left-hand-side of some grammar rule, and its children nodes correspond to the syntactic types on the right-hand-side of that grammar rule. For any unambiguously defined language (such as SIMPLE), each well-formed program corresponds to exactly one AST. A node is a child of another node if it appears directly below it in AST. Child relationship is shown as a solid edge in Figures 2, 3 and 4. 

## 3.2 Control Flow Graph
Details will be added in the Full (Basic + Advanced) SPA requirements.

## 3.3 Program Design Entities
The information stored in PKB about the SIMPLE program includes program design entities. The design entities characterize and help us refer to different abstraction from the program. A list of design entities for SIMPLE follows:

* procedure
* stmt
* stmtLst
* read (statement)
* print (statement)
* assign (statement)
* call (statement)
* while (statement)
* if (statement)
* variable
* constant

## 3.4 Program Design Abstractions

Program design abstractions are relationships among [program design entities](#33-program-design-entities). These relationships are divided between [basic](#341-basic-relationships) and [advanced relationships](#342-advanced-relationships).

##### Code 5: SIMPLE program used to explain basic relationships and basic PQL queries. 
##### For simplicity, procedures main, readPoint and printResults are excluded from statement numbering. 
```
    procedure main {
      flag = 0;
      call computeCentroid;
      call printResults;
    }
    procedure readPoint {
        read x;
        read y;
    }
    procedure printResults {
        print flag;
        print cenX;
        print cenY;
        print normSq;
    }
    procedure computeCentroid {
01        count = 0;
02        cenX = 0;
03        cenY = 0;
04        call readPoint;
05        while ((x != 0) && (y != 0)) {
06            count = count + 1;
07            cenX = cenX + x;
08            cenY = cenY + y;
09            call readPoint;
        }
10        if (count == 0) then {
11            flag = 1;
        } else {
12            cenX = cenX / count;
13            cenY = cenY / count;
        }
14        normSq = cenX * cenX + cenY * cenY;
    }
```

### 3.4.1 Basic Relationships

A list of basic relationships:

| Design Abstraction                     | Relationship between            |
|----------------------------------------|---------------------------------|
|[Follows/Follows* ](#a-followsfollows) |Statements                       |
|[Parent/ Parent*](#b-parentparent)     |Statements                       |
|[Uses](#c-uses)                         |Statement/Procedure and Variable |
|[Modifies](#d-modifies)                 |Statement/Procedure and Variable |

#### a. Follows/Follows*

**Definition:**

For any statements s1 and s2:

* Follows (s1, s2) holds if they are at the same nesting level, in the same statement list (stmtLst), and s2 appears in the program text immediately after s1
* Follows\* (s1, s2) holds if
    * Follows (s1, s2) or
    * Follows (s1, s) and Follows\* (s, s2) for some statement s

Follows\* is the transitive closure of Follows. 

With reference to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), statements are referenced via their [statement numbers](#22-statement-numbers), e.g, Follows (4, 5). Statement number ‘5’ refers to the whole while statement, including lines 5-9, rather than to the program line “while ((x != 0) && (y != 0)) {“ only. Similarly, statement number ‘10’ refers to the whole if statement including lines 10-13.

For example, in procedure computeCentroid ([Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries)) the following relationships hold (are true): 

* Follows (1, 2)
* Follows (4, 5)
* Follows (5, 10)
* Follows\* (3,10)
* Follows\* (1, 14)

In contrast, the following relationships are false:

* Follows (5, 6)
* Follows (9, 10)
* Follows (11, 12)
* Follows\* (12, 14)

(Hint: It is useful to check which statement list directly contains the statement mentioned in a relationship.)

#### b. Parent/Parent*

**Definition:**

For any statements s1 and s2:

* Parent (s1, s2) holds if s2 is directly nested in s1
* Parent\* (s1, s2) holds if
    * Parent (s1, s2) or
    * Parent (s1, s) and Parent\* (s, s2) for some statement s

Parent\* is the transitive closure of Parent.

As in the case of Follows,  number ‘5’ refers to the whole while statement and number ‘10’ refers to the whole if statement for [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries).

For example, in procedure computeCentroid ([Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries)) the following relationships hold: 
* Parent (5, 7)
* Parent (5, 8)
* Parent (10, 11)
* Parent (10, 13)
* Parent\* (5, 7)
* Parent\* (10, 13)

The following relationships are false:
* Parent (2, 3)
* Parent (4, 7)
* Parent (9, 5)
* Parent\* (10, 14)

(Hint: The first statement should be a container statement, while the second statement should be nested inside the first statement.)

#### c. Uses

|For Design Entities                                 | Definition                                                                                                                             |
|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
|Assignment  a <br> Variable v                       | Uses (a, v) holds if variable v appears on the right hand side of a.                                                                   |
|Print statement pn <br> Variable v                  | Uses (pn, v) holds if variable v appears in pn.                                                                                        |
|Container statement s (if or while) <br> Variable v | Uses (s, v) holds if v appears in the condition of s, or there is a statement s1 in the container such that Uses(s1, v) holds          |
|Procedure p <br> Variable v                         | Uses (p, v) holds if there is a statement s in p or in a procedure called (directly or indirectly) from p such that Uses (s, v) holds. |
|Procedure call c (“call p“) <br> Variable v         |Uses (c, v) is defined in the same way as Uses (p, v).                                                                                  |

With reference to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), statements are referenced via their [statement numbers](#22-statement-numbers), variables via their variable names, and procedures via their procedure names. 

For example, in program main ([Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries)) the following relationships hold (are true):
* Uses (7, “x”)
* Uses (10, “count”)
* Uses (10, “cenX”)
* Uses (“main”, “cenX”)
* Uses (“main”, “flag”)
* Uses (“computeCentroid”, “x”)

If a number refers to statement s that is a procedure call, then Uses (s, v) holds for any variable v used in the called procedure (or in any procedure called directly or indirectly from that procedure). For example, “flag” is used in the print statement of procedure printResults; hence the call statement to printResults in procedure main uses flag; therefore, “main” uses “flag”.

Also, if a number refers to a container statement s (while or if statement), then Uses (s, v) holds for any variable used by any statement in the container s (including call statements), or used in the condition of s. 

For example, statement 10 contains statement 12 that uses “cenX”; hence 10 uses “cenX”. In contrast, the following relationships are false (do not hold):
* Uses (3, “count”)
* Uses (10, “flag”)
* Uses (9, “y”)

#### d. Modifies

|For Design Entities                                 | Definition                                                                                                                                      |
|----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
|Assignment  a <br> Variable v                       | Modifies (a, v) holds if variable v appears on the left hand side of a.                                                                         |
|Read statement r <br> Variable v                    | Modifies (r, v) holds if variable v appears in r.                                                                                               |
|Container statement s (if or while) <br> Variable v | Modifies (s, v) holds if  there is a statement s1 in the container such that Modifies (s1, v) holds.                                            |
|Procedure p <br> Variable v                         | Modifies (p, v) holds if there is a statement s in p or in a procedure called (directly  or indirectly) from p such that Modifies (s, v) holds. |
|Procedure call c (“call p“) <br> Variable v         | Modifies (c, v) is defined in the same way as Modifies (p, v).                                                                                  |

With reference to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), statements are referenced via their [statement numbers](#22-statement-numbers), variables via their variable names, and procedures via their procedure names. 

For example, in program main ([Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries)) the following relationships hold (are true):

* Modifies (1, “count”)
* Modifies (7, “cenX”)
* Modifies (9, “x”)
* Modifies (10, “flag”)
* Modifies (5, “x”)
* Modifies (“main”, “y”)

If a number refers to statement s that is a procedure call, then Modifies (s, v) holds for any variable v modified in the called procedure (or in any procedure called directly or indirectly from that procedure). For example, “y” is modified in the call statement “call computeCentroid” from “main” because procedure “computeCentroid” calls procedure “readPoint” that modifies “y” in a read statement. 

Also, if a number refers to a container statement s (while or if statement), then Modifies (s, v) holds for any variable modified by any statement in the container s (including call statements). For example, statement 5 contains statement 9 that modifies “x” (in procedure readPoint read statement); hence 5 modifies “x”.

The following relationships are false (do not hold):
* Modifies (5, “flag”)
* Modifies (“printResults”, “normSq”)

### 3.4.2 Advanced Relationships

Details will be added in the Full (Basic + Advanced) SPA requirements.

# 4 Query Language (PQL)

PQL queries are expressed in terms of program design models ([entities](#33-program-design-entities) and [abstractions](#34-program-design-abstractions)). In general, queries reference design entities (such as procedure, variable, assign, etc.), attributes (such procedure.procName or variable.varName), relationships (such as Modifies (procedure, variable)) and syntactic patterns (such as assign (variable, expr)). Evaluation of a query yields a list of program elements that match a query. Program elements are specific instances of design entities, for example, procedure named “main”, statement number 35, or variable named “x”.

## 4.1 Basic Query Language

Basic queries in PQL contain:

* Declaration of synonyms to be used in the query
    * Example: procedure p; variable v;  (p: entity procedure, v: entity variable)
* Select clause specifies query result
    * Single return values
    * One such that clause constrains the results in terms of relationships
    * One pattern clause constrain results in terms of code patterns
* Query results must check (make true) all clauses

### Grammar of basic PQL:

<br>

**Meta symbols:**

a\*     - repetition 0 or more times of a

a+        - repetition 1 or more times of a

[ a ]      - repetition 0 or one occurrence of ‘a’

a | b     - a or b

brackets ( and ) are used for grouping


<br>

**Lexical tokens:**

LETTER: A-Z | a-z -- capital or small letter

DIGIT: 0-9

IDENT : LETTER ( LETTER | DIGIT )\*

NAME : LETTER ( LETTER | DIGIT )\*

INTEGER : DIGIT+

<br></br>

synonym : IDENT

stmtRef : synonym | ‘\_’ | INTEGER

entRef : synonym | ‘\_’ | ‘"’ IDENT ‘"’


<br>

**Grammar rules:**

select-cl : declaration\* ‘Select’ synonym [ suchthat-cl ]   [ pattern-cl ]

declaration : design-entity synonym (‘,’ synonym)\* ‘;’

design-entity : ‘stmt’ | ‘read’ | ‘print’ | ‘call’ | ‘while’ | ‘if’ | ‘assign’ | ‘variable’ | ‘constant’ | ‘procedure’

suchthat-cl : ‘such that’ relRef

 <br></br>

relRef : Follows | FollowsT | Parent | ParentT | UsesS | UsesP | ModifiesS | ModifiesP

Follows : ‘Follows’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

FollowsT : ‘Follows\*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

Parent : ‘Parent’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

ParentT : ‘Parent\*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

UsesS : ‘Uses’ ‘(’ stmtRef ‘,’ entRef ‘)’

UsesP : ‘Uses’ ‘(’ entRef ‘,’ entRef ‘)’

ModifiesS : ‘Modifies’ ‘(’ stmtRef ‘,’ entRef ‘)’

ModifiesP : ‘Modifies’ ‘(’ entRef ‘,’ entRef ‘)’

Note: It is semantically invalid to have ‘\_’ as the first argument for Modifies and Uses because it is unclear whether ‘\_’ stands for a statement or a procedure. 

 <br></br>

pattern-cl : ‘pattern’ syn-assign ‘(‘ entRef ‘,’ expression-spec ’)’ 

// syn-assign must be declared as synonym of assignment (design entity ‘assign’).

expression-spec :  ‘"‘ expr’"’ | ‘\_’ ‘"’ expr ‘"’ ‘\_’ | ‘\_’

expr: expr ‘+’ term | expr ‘-’ term | term

term: term ‘\*’ factor | term ‘/’ factor | term ‘%’ factor | factor

factor: var\_name | const\_value | ‘(’ expr ‘)’

var\_name: NAME

const\_value : INTEGER

<br></br>

**Notes:**
1. PQL is case-sensitive. The grammar shows the accepted casing for the keywords of the language. Due to case-sensitivity, synonyms “abc” and “Abc” are two different synonyms.
2. Spaces (including multiple spaces and tabs, or no spaces) can be used freely in PQL. For example, tokenizer should recognize three tokens ‘x’, ‘+’ and ‘y' in any of the following three character streams: 
    * x+y, x + y, x +y

With respect to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), a few examples of simple questions that can be translated into PQL queries follow:

### a Queries with no such that and pattern clause

**Q1. What are the procedures in the program?**

_procedure p;_

_Select p_

The declaration “procedure p” refers to entities of type procedures found in the SIMPLE program that is analyzed. This query returns as a result all the procedures in the program. The results are displayed as a list of procedure names.

With respect to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), the results of evaluating the query are:

-- answer: _procedures “main”, “readPoint”, “printResults”, “computeCentroid”_

In your SPA implementation, the format of the result should be a list of strings without quotes (“) and additional words such as “procedures” :

-- answer:  _main, readPoint, printResults, computeCentroid_

The order of the names of the procedures does not matter. Hence, another correct result is: 

-- answer: _printResults, main, readPoint, computeCentroid_

<br></br>

**Q2. What are the variables in the program?**

_variable v;_

_Select v_

The query returns all variable names:

-- answer: _variables “flag”, “count”, “cenX”, “cenY”, “x”, “y”, “normSq”_

In your SPA implementation, the format of the result should be a list of strings without quotes (“) and additional words such as “variables” :

-- answer: _flag, count, cenX, cenY, x, y, normSq_

### b Queries with one such that clause

**Q3. Which statements follow assignment 6 directly or indirectly?**

_stmt s;_

_Select s such that Follows\* (6, s)_

-- answer: _statements #7, #8, and #9_

In your SPA implementation, the format of the result should be a list of statement numbers, without # and words such as “statements” or “stmts”:

-- answer: _7, 8, 9_

**Q4. Which variables have their values modified in statement 6?**

_variable v;_

_Select v such that Modifies (6, v)_

-- answer: _variable “count”_

**Q5. Which variables are used in assignment 14?**

_variable v;_

_Select  v such that Uses (14, v)_

-- answer:  _variables “cenX” and “cenY”_

**Q6. Which procedures modify variable “x”?**

_variable v; procedure p;_

_Select p such that  Modifies (p, “x”)_

-- answer:  _procedures “main”, “computeCentroid” and “readPoint”_

**Q7. Find assignments within a loop.**

_assign a; while w;_

_Select a such that Parent\* (w, a)_

-- answer: _statements #6, #7 and #8_

**Q8. Which is the parent of statement #7?**

_stmt s;_

_Select s such that Parent (s, 7)_

-- answer: _statement #5_

### c Queries with one pattern clause

You may want to find all places in you code that match a code pattern. In such cases you can use pattern clause in a PQL query. The pattern clause for expressions comprises of a synonym name of type variable, the pattern for the left hand side (LHS) of the expression, and the pattern for the right hand side (RHS) of the expression. LHS can be an exact match (a variable name between double quotes), a synonym of type variable, or anything/unrestricted (represented using “\_”).  RHS can be an exact match (expression between double quotes), a partial match (subexpression between double quotes surrounded by “\_”), or anything/unrestricted (represented using “\_”). 

Assuming your SIMPLE source code contains only one procedure with only one assignment (stmt# 1):

1. x = v + x \* y + z \* t

Which of the following patterns match this assignment statement?

_assign a;_

| Pattern PQL query | Returns | Explanation |
|-------------------|---------|-------------|
| Select a pattern a ( \_ , “v + x \* y + z \* t”) | stmt #1 | Exact pattern match |
| Select a pattern a ( \_ , “v”) | none | stmt #1 contains other expression terms other than v |
| Select a pattern a ( \_ , \_“v”\_) | stmt #1 | stmt #1 contains v as part of the expression on the RHS |
| Select a pattern a ( \_ , \_“x\*y”\_) | stmt #1 | stmt #1 contains x\*y as a term on the RHS |
| Select a pattern a ( \_ , \_“v+x”\_) | none | stmt #1 does not contain v+x as a sub-expression on the RHS |
| Select a pattern a ( \_ , \_“v+x\*y”\_) | stmt #1 | stmt #1 contains v+x\*y as a sub-expression on the RHS |
| Select a pattern a ( \_ , \_“y+z\*t”\_) | none | stmt #1 does not contain y+z\*t as a sub-expression on the RHS |
| Select a pattern a ( \_, \_“x \* y + z \* t”\_) | none | stmt #1 does not contain x\*y+z\*t as a sub-expression on the RHS |
| Select a pattern a ( \_ , _“v + x \* y + z \* t”\_) | stmt #1 | stmt #1 contains v+x\*y+z\*t as a sub-expression on the RHS |

All sub-expressions in pattern matching an expression are sub-trees in the [AST](#31-abstract-syntax-tree-ast-for-simple-programs).

As such, all subexpressions for stmt# 1 are:

* x, y, z, t, v
* v, x \* y, z \* t,
* v +x \* y,
* v + x \* y + z \* t

Another way to identify a sub-expression is to use brackets, and every bracket is a sub-expression:

1. x = (((v) + ((x) \* (y))) + ((z) \* (t)))

Do not forget that expression in SIMPLE are left-associative (by [CSG](#23-syntax-grammar-of-simple)).

With reference to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), the following questions can be translated into PQL queries:

**Q9. Find assignments that contain expression count + 1 on the right hand side**

_assign a;_

_Select a pattern a ( \_ , “count + 1”)_

-- answer: _statement #6_

**Q10. Find assignments that contain sub-expression cenX \* cenX on the right hand side and normSq on the left hand side**

_assign a;_

_Select a pattern a ( “normSq” , \_“cenX \* cenX”\_)_

-- answer: _statement #14_

Same query can be written using a different variable name:

_assign newa;_

_Select newa pattern newa ( “normSq” , \_“cenX \* cenX”\_)_

-- answer: _statement #14_

### d Queries with one pattern clause and one such that

**Q11: Find while loops with assignment to variable “count”**

_assign a; while w;_

_Select w such that Parent\* (w, a) pattern a (“count”, \_)_

-- answer: _statement #5_

**Q12. Find assignments that use and modify the same variable**

_assign a; variable v;_

_Select a such that Uses (a, v) pattern a (v, \_)_

-- answer: _assignments #6, #7, #8, #12, and #13_

Note that many questions can be correctly translated in multiple ways into PQL. Moreover, results returned by a query must satisfy all conditions (clauses) of the query at the same time. Changing the order of conditions (clauses) in a query does not change the query result; but changing the order of conditions may affect query evaluation time. For example: <!-- TODO: is it meant to end here? -->

**Q13: Find assignments that use and modify the variable “x”**

_assign a; while w;_

_Select a  pattern a (“x”, \_) such that Uses (a, “x”)_ 

or

_Select a such that Uses (a, “x”) pattern a (“x”, \_)_

-- answer: _none_

**Q14:  Find assignments that are nested directly or indirectly in a while loop and modify the variable “count”**

_assign a; while w;_

_Select a such that Parent\* (w, a) pattern a (“count”, \_)_

or

_Select a pattern a (“count”, \_) such that Parent\* (w, a)_

-- answer: _statement #6_

The format of the result returned by PQL queries is summarized below:

| Select | Should return |
|--------|---------------|
| Statement <br> (stmt / read / print / call / while / if / assign) | Statement number |
| Variable | Name (no need to use “”) |
| Procedure | Name (no need to use “”) |
| Constant | Constant value |
| Empty result (no entities matching the query) | On paper, keyword “none” <br> In your SPA implementation, do not populate the list of results with any values (not even keyword “none”) |

## 4.2 Advanced Query Language

Details will be added in the Full (Basic + Advanced) SPA requirements. 






* 1\. [Motivation](#1-motivation)
    * 1.1\. [What is a SPA and how is it used?](#11-what-is-a-SPA-and-how-is-it-used)
    * 1.2\. [How does a SPA work?](#12-how-does-a-spa-work)
* 2\. [Source Language SIMPLE](#2-source-language-simple)
    * 2.1\. [SIMPLE Language Rules](#21-simple-language-rules)
    * 2.2\. [Statement Numbers](#22-statement-numbers)
    * 2.3\. [Syntax Grammar of SIMPLE](#23-syntax-grammar-of-simple)
        * 2.3.1\. [Concrete Syntax Grammar (CSG) for SIMPLE](#231-concrete-syntax-grammar-csg-for-simple)
        * 2.3.2\. [Abstract Syntax Grammar (ASG) for SIMPLE](#232-abstract-syntax-grammar-asg-for-simple)
* 3\. [Types of Information Stored in PKB](#3-types-of-information-stored-in-pkb)
    * 3.1\. [Abstract Syntax Tree (AST) for SIMPLE programs](#31-abstract-syntax-tree-ast-for-simple-programs)
    * 3.2\. [Control Flow Graph](#32-control-flow-graph)
    * 3.3\. [Program Design Entities](#33-program-design-entities)
    * 3.4\. [Program Design Abstractions](#34-program-design-abstractions)
        * 3.4.1\. [Basic Relationships](#341-basic-relationships)
            * a\. [Follows/Follows*](#a-followsfollows)
            * b\. [Parent/Parent*](#b-parentparent)
            * c\. [Uses](#c-uses)
            * d\. [Modifies](#d-modifies)
        * 3.4.2\. [Advanced Relationships](#342-advanced-relationships)
* 4\. [Query Language (PQL)](#4-query-language-pql)
    * 4.1\. [Basic Query Language](41-basic-query-language)
        * [Grammar of basic PQL:](#grammar-of-basic-pql)
        * a. [Queries with no such that and pattern clause](#a-queries-with-no-such-that-and-pattern-clause)
        * b. [Queries with one such that clause](#b-queries-with-one-such-that-clause)
        * c. [Queries with one pattern clause](#c-queries-with-one-pattern-clause)
        * d. [Queries with one pattern clause and one such that clause](#d-queries-with-one-pattern-and-such-that-clause)
    * 4.2\. [Advanced Query Language](#42-advanced-query-language)

# 1 Motivation

Some companies spend as much as 80% of software budgets on software maintenance. During software maintenance, programmers spend almost 50% of the time trying to understand a program. Therefore, methods and tools that can ease program understanding have a potential to substantially cut development costs.

During program maintenance, programmers often try to locate code relevant to the maintenance task in hand. Here are examples of questions programmers might ask to locate code of interest:

* I need to find code that implements salary computation rules!
* Where is variable ‘x’ modified? Where is it used?
* I need to find all statements with sub-expression x\*y+z
* Which statements affect value of ‘x’ at statement #120?
* Which statements can be affected if I modify statement #20?

To answer the above questions, a programmer may need to examine huge amount of code. Doing this by hand may be time consuming and error prone.

## 1.1 What is a SPA and how is it used?

A **Static Program Analyzer (SPA for short**) is an interactive tool that automatically answers queries about programs. In this project, we design and implement an SPA for SIMPLE source language.

The following scenario describes how an SPA is used by users:

1. John, a programmer, is given a task to fix an error in a program.
2. John feeds the program into SPA for automated analysis. The SPA parses a program into the internal representation stored in a Program Knowledge Base (PKB).
3. Now, John can start using SPA to help him find program statements that cause the crash. John repeatedly enters queries to the SPA. The SPA evaluates queries and displays results. John analyses query results and examines related sections of the program trying to locate the source of the error.
4. John finds program statement(s) responsible for an error. Now he is ready to modify the program to fix the error. Before that, John can ask the SPA more queries to examine a possible unwanted ripple effect of changes he intends to do.

From the users’ point of view, there are three actions that need to take place during static analysis: enter source program, enter query, and view query results.

## 1.2 How does a SPA work?

To answer program queries, the SPA must first analyze a source program and extract relevant [program design entities](#33-program-design-entities), [program design abstractions](#34-program-design-abstractions), [Abstract Syntax Tree (AST)](#31-abstract-syntax-tree-ast-for-simple-programs), and program [Control Flow Graph (CFG)](32-control-flow-graph) that are stored in a Program Knowledge Base (PKB). Secondly, the SPA must provide the user with means to ask questions about programs. These questions are written in a formal [Program Query Language (PQL)](#4-query-language-pql). SPA processes the PQL queries based on the information found in the PKB and returns the results to the user.

[Figure 1](#figure-1-components-of-a-static-program-analyzer) shows the main components of SPA. The users use the User Interface (UI) to enter a source program written in a simplified programming language called [SIMPLE](#2-source-language-simple). SPA Source Processor parses the source program according to the [syntax grammar](#23-Syntax-grammar-of-simple), extracts information, and stores it in PKB. These design abstractions include relationships (such as Calls, Modifies, Uses, etc.) defined for program design entities (such as procedure, statement, variable). Furthermore, the user inputs queries written in [PQL](#4-query-language-pql) using the SPA’s user interface. The queries are validated and evaluated by a Query Processing Subsystem(QP). To answer queries, QP makes use of the program design abstractions stored in the PKB in table form. Finally, the query results are displayed by the UI to the user.

###### Figure 1: Components of a Static Program Analyzer
![figure-1](images/fig1.png)

# 2 Source Language SIMPLE 

The static analysis is done on a simplified programming language called SIMPLE.  SIMPLE is designed for the purpose of experimenting with SPA techniques, not as a language for solving real programming problems. It is designed for the purpose of this project to allow students to complete the project in one semester. However, SIMPLE contains all the basic constructs of a programming language for writing meaningful programs. The name of a SIMPLE program is given by the name of the first procedure in the program text.

Several sample programs that can be written in SIMPLE are shown below:

##### Code 1: Compute average of three integer numbers in SIMPLE.
```
procedure computeAverage {

    read num1;
    read num2;
    read num3;

    sum = num1 + num2 + num3;
    ave = sum / 3;

    print ave;
}
```

##### Code 2: Print numbers in ascending order in SIMPLE.
```
procedure printAscending {
    read num1;
    read num2;
    noSwap = 0;

    if (num1 > num2) then {
      temp = num1;
      num1 = num2;
      num2 = temp;
    } else {
      noSwap = 1;
    }

    print num1;
    print num2;
    print noSwap;
}
```

##### Code 3: Compute the sum of the digits of an integer in SIMPLE.
```
procedure sumDigits {
    read number;
    sum = 0;
   
    while (number > 0) {
        digit = number % 10;
        sum = sum + digit;
        number = number / 10;
    }

    print sum;
}
```

##### Code 4: Program with multiple procedures in SIMPLE.

```
     procedure main {
01      flag = 0;
02      call computeCentroid;
03      call printResults;
     }
     procedure readPoint {
04        read x;
05        read y;
    }
    procedure printResults {
06        print flag;
07        print cenX;
08        print cenY;
09        print normSq;
    }
    procedure computeCentroid {
10        count = 0;
11        cenX = 0;
12        cenY = 0;
13        call readPoint;
14        while ((x != 0) && (y != 0)) {
15            count = count + 1;
16            cenX = cenX + x;
17            cenY = cenY + y;
18            call readPoint;
        }
19        if (count == 0) then {
20            flag = 1;
        } else {
21            cenX = cenX / count;
22            cenY = cenY / count;
        }
23        normSq = cenX \* cenX + cenY \* cenY;
    }
```

## 2.1 SIMPLE Language Rules

The following general rules apply for SIMPLE:

* A program consists of **one or more procedures**. Program execution starts by calling the first procedure.
* **Procedures**: non-empty list of statements, no parameters, no nesting, no recursion
* **Variables**: unique names, global scope, integer type, no declarations
* **Statements**: assignments, while loops, if-then-else statements, call statements, print,  read
* **Conditions**: Boolean expressions containing operators
* **Operators**: `+, -, *, /, %, <, >`, etc.
* No arrays, no pointers

Program statements are of the following types:

* Procedure call, e.g., `call readPoint;`
    * Call procedure by name
* Assignment, e.g., `x = 2;  x = a + 2 * b`;
    * Left hand side of the assignment is assigned with the expression on the right hand side. 
* While statement, e.g., `while  (i > 0) { … }`
    * Execute statements in the while body until the condition becomes false
* If statement, e.g.,  `if (i > 0) then { … }  else { … }`
    * If condition is true, execute “then” branch; otherwise execute “else” branch. The else-branch is mandatory.
* Read input, e.g., `read x;`
    * **Note that this is NOT to read the value from the variable.**
    * Read the value for a variable from standard input (console). It is similar to scanf and cin in C/C++. 
* Print output, e.g., `print x;`
    * Print statement outputs the value of a variable to standard output.

## 2.2 Statement Numbers

The statements in a SIMPLE program are indexed for easy referencing. The procedure definition does not receive an index. Furthermore, empty lines, “`else`" keywords on a line, curly brackets on a line do not receive an index. The first statement in the program located in the first procedure of the program is statement number 1 (stmt#1). The numbering continues from one procedure to the next. An example of how statements are numbered is shown in [Code 4](#code-4-program-with-multiple-procedures-in-simple) snippet. 

## 2.3 Syntax Grammar of SIMPLE

Once a SIMPLE program is entered through the user interface, the first step of the static program analysis is to parse the program. A program in SIMPLE is correct if it follows all the defined language rules. The rules are defined as a concrete syntax grammar (CSG) . CSG contains rules (or grammar productions) that are written using terminals and non-terminals. Keywords (terminals) are between apostrophes (e.g., ‘procedure’, ‘)’, ‘+’, ‘while’, ‘if’, etc.).  Non-terminals are in lower-casing (e.g. var\_name, term, expr, stmt\_list, etc).

For example, the grammar for SIMPLE starts with a non-terminal “program”. A program contains one or more procedures. Each procedure is defined using the terminal keyword ‘procedure’, followed by a procedure name (non-terminal proc\_name), followed by the keyword ‘{‘, followed by a statement list (non-terminal stmtLst), followed by ‘}’. Non-terminal stmtLst contains one or more statements (stmt), and stmt can be a read, print, call, while, if or assign statement.

### 2.3.1 Concrete Syntax Grammar (CSG) for SIMPLE


**Meta symbols:**

a\*     - repetition 0 or more times of a

a+        - repetition 1 or more times of a

a | b     - a or b

brackets ( and ) are used for grouping

<br></br>

**Lexical tokens:**

LETTER: A-Z | a-z -- capital or small letter

DIGIT: 0-9

NAME: LETTER (LETTER | DIGIT)\*  -- procedure names and variables are strings of letters, and digits, starting with a letter

INTEGER: DIGIT+  -- constants are sequences of digits

<br></br>

**Grammar rules:**

program: procedure+

procedure: ‘procedure’ proc\_name ‘{‘ stmtLst ‘}’

stmtLst: stmt+

stmt: read | print | call | while | if | assign

read: ‘read’ var\_name’;’

print: ‘print’ var\_name’;’

call: ‘call’ proc\_name ‘;’

while: ‘while’ ‘(’ cond\_expr ‘)’ ‘{‘ stmtLst ‘}’

if: ‘if’ ‘(’ cond\_expr ‘)’ ‘then’ ‘{‘ stmtLst ‘}’ ‘else’ ‘{‘ stmtLst ‘}’

assign: var\_name ‘=’ expr ‘;’

cond\_expr: rel\_expr | ‘!’ ‘(’ cond\_expr ‘)’ | ‘(’ cond\_expr ‘)’ ‘&&’ ‘(’ cond\_expr ‘)’ | ‘(’ cond\_expr ‘)’ ‘||’ ‘(’ cond\_expr ‘)’

rel\_expr: rel\_factor ‘>’ rel\_factor | rel\_factor ‘>=’ rel\_factor | rel\_factor ‘<’ rel\_factor | rel\_factor ‘<=’   rel\_factor | rel\_factor ‘==’ rel\_factor | rel\_factor ‘!=’ rel\_factor

rel\_factor: var\_name | const\_value | expr

expr: expr ‘+’ term | expr ‘-’ term | term

term: term ‘\*’ factor | term ‘/’ factor | term ‘%’ factor | factor

factor: var\_name | const\_value | ‘(’ expr ‘)’

var\_name, proc\_name: NAME

const\_value: INTEGER

<br></br>

**Additional rules that cannot be captured by the concrete syntax grammar follow:**
1. Two procedures with the same name is considered an error.
2. Call to a non-existing procedure produces an error
3. Recursive and cyclic calls are not allowed. For example, procedure A calls procedure B, procedure B calls C, and C calls A should not be accepted in a correct SIMPLE code. 

**Notes:**

1. SIMPLE is case-sensitive. The grammar shows the accepted casing for the keywords of the language. Due to case-sensitivity, variables “abc” and “Abc” are two different variables. 
2. Spaces (including multiple spaces, tabs, and newlines, or no spaces) can be used freely in SIMPLE. For example, tokenizer should recognize three tokens ‘x’, ‘+’ and ‘y” in any of the following four character streams:
    * x+y,      x + y,   x +y, 
```
x
+
y
```

3. The statements are indexed starting from 1, according to 2.2, but the statement numbers are not part of the SIMPLE syntax.
4. Procedure names can be the same as variable names. 
5. Logical expressions may only appear as the conditions for while/if statements and they are fully bracketed.
6. Constants are sequences of digits. If more than one digit, the first digit cannot be 0
7. Print statements only print a single variable (followed by a new line).
8. Read statements read in an integer for a single variable.
9. There are no Boolean values (true / false) since it is not meaningful. Example: while (true) {…} is always an infinite loop since there is no break or return. To get the same behaviour, flag variables can be set as 1 or 0 with comparison.
10. Expressions are left-associative due to the following grammar rules:
    * expr: expr ‘+’ term | expr ‘-’ term | term
    * term: term ‘\*’ factor | term ‘/’ factor | term ‘%’ factor | factor
    * factor: var\_name | const\_value | ‘(’ expr ‘)’

A concrete syntax grammar defines the language and its vocabulary. However, sometimes you might need to use abstractions to define a language. In that case, the abstract syntax grammar defines the relationships among different abstractions in a language, without defining the exact vocabulary. For example, an expression (non-terminal expr) in the ASG of SIMPLE may be a plus, minus, times, div, or mod expression or a reference (non-terminal ref). There might be multiple concrete syntax grammars for the same abstract syntax grammar. 

### 2.3.2 Abstract Syntax Grammar (ASG) for SIMPLE

**Meta symbols:**

a+ means a list of 1 or more a’s; 

‘|’ means or

<br></br>

**Lexical tokens:**

LETTER: A-Z | a-z -- capital or small letter

DIGIT: 0-9

NAME: LETTER (LETTER | DIGIT)\* 

INTEGER: DIGIT+ 

<br></br>

**Grammar rules:**

program: procedure+

procedure: stmtLst

stmtLst: stmt+

stmt: read | print | call | while | if | assign

read, print: variable

while: cond\_expr stmtLst

if: cond\_expr  stmtLst stmtLst

assign: variable  expr

cond\_expr: rel\_expr | not | and | or

not: cond\_expr

and, or: cond\_expr cond\_expr

rel\_expr: gt | gte | lt | lte | eq | neq

gt, gte, lt, lte, eq, neq: rel\_factor rel\_factor

rel\_factor: variable | constant | expr

expr: plus | minus | times | div | mod | ref

plus, minus, times, div, mod: expr  expr

ref: variable | constant 

<br></br>

**Attributes and attribute value types:**

procedure.procName, call.procName, variable.varName, read.varName, print.varName: NAME

constant.value: INTEGER

stmt.stmt#, read.stmt#, print.stmt#, call.stmt#, while.stmt#, if.stmt#, assign.stmt#: INTEGER

# 3 Types of Information Stored in PKB

As mentioned in [Section 1.2](#12-how-does-a-spa-work), once SPA parses the program it populates the information in the Program Knowledge Base (PKB). The information in the PKB is structured using tables, control flow graph,  and/or [abstract syntax tree]((#31-abstract-syntax-tree-ast-for-simple-programs)). The tables store [program design abstractions](#34-program-design-abstractions) in the form of relationships (e.g., Follows, Modifies) between [program design entities](#33-program-design-entities) (e.g., statements, variables). The program design abstractions and entities are used to write queries in Program Query Language (PQL).

## 3.1 Abstract Syntax Tree (AST) for SIMPLE programs

In general, an abstract syntax tree (AST) is a tree representation of the abstract syntactic structure of source code written in a programming language. Each node of the tree denotes a construct occurring in the source code. The syntax is "abstract" in not representing every detail appearing in the real syntax. For instance, grouping parentheses are implicit in the tree structure, and a syntactic construct like an if-condition-then expression is denoted by means of a single node with two branches.

Core requirements when representing information in the AST include the following:

* The order of executable statements must be explicitly represented and well defined.
* Left and right components of binary operations must be stored and correctly identified.
* Identifiers and their assigned values must be stored for assignment statements.

AST is a schematic representation in the format of a tree of the SIMPLE program. The nodes typically correspond with the non-terminals of the [syntax grammar](#23-syntax-grammar-of-simple) (procedure, assign, if, while, plus, etc). The directed edges appear for each grammar rule (production). 

[Figure 2](#figure-2-ast-fragment-of-a-while-loop) shows a simplified representation of an AST for the while statement in the following code fragment:

```
while (i > 0) {

    x = x + z * 5;

    z  = 2;

    if (x > 0) then {…} else {…}

}
```

###### Figure 2: AST fragment of a while loop
![figure-2](images/fig2.png)

Formally, AST nodes are labeled with values (procedure/variable names, constants - placed before ‘:’) and syntactic types (placed after ‘:’). For example, node readPoint:call represents a call to the procedure readPoint, and cenX:variable a node representing variable cenX. [Figure 3](#figure-3-full-ast-for-program-main-in-simple-code-4-example) shows a full AST for program Main in [Code 4](#code-4-program-with-multiple-procedures-in-simple) example.

###### Figure 3: Full AST for program Main in SIMPLE [Code 4](#code-4-program-with-multiple-procedures-in-simple) example. 
![figure-3](images/fig3.png)

The graphical representation is flexible, as long as nodes of the tree are correct and the links in the tree match the SIMPLE program. For example, you may simplify the representation of a :plus node to a simple “+” sign in AST that correctly connects with the other elements of the assignment. [Figure 4](#figure-4-example-asts-for-expressions) shows a few ASTs for expressions containing plus and times operations in simplified representation. Note again that expressions are left-associative (see AST for “x+y+z” below).   

###### Figure 4: Example ASTs for expressions 
![figure-4](images/fig4.png)

Observe that the AST is built strictly according to abstract syntax grammar rules for SIMPLE. Each non-leaf node corresponds to a syntactic type on the left-hand-side of some grammar rule, and its children nodes correspond to the syntactic types on the right-hand-side of that grammar rule. For any unambiguously defined language (such as SIMPLE), each well-formed program corresponds to exactly one AST. A node is a child of another node if it appears directly below it in AST. Child relationship is shown as a solid edge in Figures 2, 3 and 4. 

## 3.2 Control Flow Graph
Details will be added in the Full (Basic + Advanced) SPA requirements.

## 3.3 Program Design Entities
The information stored in PKB about the SIMPLE program includes program design entities. The design entities characterize and help us refer to different abstraction from the program. A list of design entities for SIMPLE follows:

* procedure
* stmt
* stmtLst
* read (statement)
* print (statement)
* assign (statement)
* call (statement)
* while (statement)
* if (statement)
* variable
* constant

## 3.4 Program Design Abstractions

Program design abstractions are relationships among [program design entities](#33-program-design-entities). These relationships are divided between [basic](#341-basic-relationships) and [advanced relationships](#342-advanced-relationships).

##### Code 5: SIMPLE program used to explain basic relationships and basic PQL queries. 
##### For simplicity, procedures main, readPoint and printResults are excluded from statement numbering. 
```
    procedure main {
      flag = 0;
      call computeCentroid;
      call printResults;
    }
    procedure readPoint {
        read x;
        read y;
    }
    procedure printResults {
        print flag;
        print cenX;
        print cenY;
        print normSq;
    }
    procedure computeCentroid {
01        count = 0;
02        cenX = 0;
03        cenY = 0;
04        call readPoint;
05        while ((x != 0) && (y != 0)) {
06            count = count + 1;
07            cenX = cenX + x;
08            cenY = cenY + y;
09            call readPoint;
        }
10        if (count == 0) then {
11            flag = 1;
        } else {
12            cenX = cenX / count;
13            cenY = cenY / count;
        }
14        normSq = cenX * cenX + cenY * cenY;
    }
```

### 3.4.1 Basic Relationships

A list of basic relationships:

| Design Abstraction                     | Relationship between            |
|----------------------------------------|---------------------------------|
|[Follows/Follows* ](#a-followsfollows) |Statements                       |
|[Parent/ Parent*](#b-parentparent)     |Statements                       |
|[Uses](#c-uses)                         |Statement/Procedure and Variable |
|[Modifies](#d-modifies)                 |Statement/Procedure and Variable |

#### a. Follows/Follows*

**Definition:**

For any statements s1 and s2:

* Follows (s1, s2) holds if they are at the same nesting level, in the same statement list (stmtLst), and s2 appears in the program text immediately after s1
* Follows\* (s1, s2) holds if
    * Follows (s1, s2) or
    * Follows (s1, s) and Follows\* (s, s2) for some statement s

Follows\* is the transitive closure of Follows. 

With reference to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), statements are referenced via their [statement numbers](#22-statement-numbers), e.g, Follows (4, 5). Statement number ‘5’ refers to the whole while statement, including lines 5-9, rather than to the program line “while ((x != 0) && (y != 0)) {“ only. Similarly, statement number ‘10’ refers to the whole if statement including lines 10-13.

For example, in procedure computeCentroid ([Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries)) the following relationships hold (are true): 

* Follows (1, 2)
* Follows (4, 5)
* Follows (5, 10)
* Follows\* (3,10)
* Follows\* (1, 14)

In contrast, the following relationships are false:

* Follows (5, 6)
* Follows (9, 10)
* Follows (11, 12)
* Follows\* (12, 14)

(Hint: It is useful to check which statement list directly contains the statement mentioned in a relationship.)

#### b. Parent/Parent*

**Definition:**

For any statements s1 and s2:

* Parent (s1, s2) holds if s2 is directly nested in s1
* Parent\* (s1, s2) holds if
    * Parent (s1, s2) or
    * Parent (s1, s) and Parent\* (s, s2) for some statement s

Parent\* is the transitive closure of Parent.

As in the case of Follows,  number ‘5’ refers to the whole while statement and number ‘10’ refers to the whole if statement for [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries).

For example, in procedure computeCentroid ([Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries)) the following relationships hold: 
* Parent (5, 7)
* Parent (5, 8)
* Parent (10, 11)
* Parent (10, 13)
* Parent\* (5, 7)
* Parent\* (10, 13)

The following relationships are false:
* Parent (2, 3)
* Parent (4, 7)
* Parent (9, 5)
* Parent\* (10, 14)

(Hint: The first statement should be a container statement, while the second statement should be nested inside the first statement.)

#### c. Uses

|For Design Entities                                 | Definition                                                                                                                             |
|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
|Assignment  a <br> Variable v                       | Uses (a, v) holds if variable v appears on the right hand side of a.                                                                   |
|Print statement pn <br> Variable v                  | Uses (pn, v) holds if variable v appears in pn.                                                                                        |
|Container statement s (if or while) <br> Variable v | Uses (s, v) holds if v appears in the condition of s, or there is a statement s1 in the container such that Uses(s1, v) holds          |
|Procedure p <br> Variable v                         | Uses (p, v) holds if there is a statement s in p or in a procedure called (directly or indirectly) from p such that Uses (s, v) holds. |
|Procedure call c (“call p“) <br> Variable v         |Uses (c, v) is defined in the same way as Uses (p, v).                                                                                  |

With reference to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), statements are referenced via their [statement numbers](#22-statement-numbers), variables via their variable names, and procedures via their procedure names. 

For example, in program main ([Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries)) the following relationships hold (are true):
* Uses (7, “x”)
* Uses (10, “count”)
* Uses (10, “cenX”)
* Uses (“main”, “cenX”)
* Uses (“main”, “flag”)
* Uses (“computeCentroid”, “x”)

If a number refers to statement s that is a procedure call, then Uses (s, v) holds for any variable v used in the called procedure (or in any procedure called directly or indirectly from that procedure). For example, “flag” is used in the print statement of procedure printResults; hence the call statement to printResults in procedure main uses flag; therefore, “main” uses “flag”.

Also, if a number refers to a container statement s (while or if statement), then Uses (s, v) holds for any variable used by any statement in the container s (including call statements), or used in the condition of s. 

For example, statement 10 contains statement 12 that uses “cenX”; hence 10 uses “cenX”. In contrast, the following relationships are false (do not hold):
* Uses (3, “count”)
* Uses (10, “flag”)
* Uses (9, “y”)

#### d. Modifies

|For Design Entities                                 | Definition                                                                                                                                      |
|----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
|Assignment  a <br> Variable v                       | Modifies (a, v) holds if variable v appears on the left hand side of a.                                                                         |
|Read statement r <br> Variable v                    | Modifies (r, v) holds if variable v appears in r.                                                                                               |
|Container statement s (if or while) <br> Variable v | Modifies (s, v) holds if  there is a statement s1 in the container such that Modifies (s1, v) holds.                                            |
|Procedure p <br> Variable v                         | Modifies (p, v) holds if there is a statement s in p or in a procedure called (directly  or indirectly) from p such that Modifies (s, v) holds. |
|Procedure call c (“call p“) <br> Variable v         | Modifies (c, v) is defined in the same way as Modifies (p, v).                                                                                  |

With reference to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), statements are referenced via their [statement numbers](#22-statement-numbers), variables via their variable names, and procedures via their procedure names. 

For example, in program main ([Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries)) the following relationships hold (are true):

* Modifies (1, “count”)
* Modifies (7, “cenX”)
* Modifies (9, “x”)
* Modifies (10, “flag”)
* Modifies (5, “x”)
* Modifies (“main”, “y”)

If a number refers to statement s that is a procedure call, then Modifies (s, v) holds for any variable v modified in the called procedure (or in any procedure called directly or indirectly from that procedure). For example, “y” is modified in the call statement “call computeCentroid” from “main” because procedure “computeCentroid” calls procedure “readPoint” that modifies “y” in a read statement. 

Also, if a number refers to a container statement s (while or if statement), then Modifies (s, v) holds for any variable modified by any statement in the container s (including call statements). For example, statement 5 contains statement 9 that modifies “x” (in procedure readPoint read statement); hence 5 modifies “x”.

The following relationships are false (do not hold):
* Modifies (5, “flag”)
* Modifies (“printResults”, “normSq”)

### 3.4.2 Advanced Relationships

Details will be added in the Full (Basic + Advanced) SPA requirements.

# 4 Query Language (PQL)

PQL queries are expressed in terms of program design models ([entities](#33-program-design-entities) and [abstractions](#34-program-design-abstractions)). In general, queries reference design entities (such as procedure, variable, assign, etc.), attributes (such procedure.procName or variable.varName), relationships (such as Modifies (procedure, variable)) and syntactic patterns (such as assign (variable, expr)). Evaluation of a query yields a list of program elements that match a query. Program elements are specific instances of design entities, for example, procedure named “main”, statement number 35, or variable named “x”.

## 4.1 Basic Query Language

Basic queries in PQL contain:

* Declaration of synonyms to be used in the query
    * Example: procedure p; variable v;  (p: entity procedure, v: entity variable)
* Select clause specifies query result
    * Single return values
    * One such that clause constrains the results in terms of relationships
    * One pattern clause constrain results in terms of code patterns
* Query results must check (make true) all clauses

### Grammar of basic PQL:

<br>

**Meta symbols:**

a\*     - repetition 0 or more times of a

a+        - repetition 1 or more times of a

[ a ]      - repetition 0 or one occurrence of ‘a’

a | b     - a or b

brackets ( and ) are used for grouping


<br>

**Lexical tokens:**

LETTER: A-Z | a-z -- capital or small letter

DIGIT: 0-9

IDENT : LETTER ( LETTER | DIGIT )\*

NAME : LETTER ( LETTER | DIGIT )\*

INTEGER : DIGIT+

<br></br>

synonym : IDENT

stmtRef : synonym | ‘\_’ | INTEGER

entRef : synonym | ‘\_’ | ‘"’ IDENT ‘"’


<br>

**Grammar rules:**

select-cl : declaration\* ‘Select’ synonym [ suchthat-cl ]   [ pattern-cl ]

declaration : design-entity synonym (‘,’ synonym)\* ‘;’

design-entity : ‘stmt’ | ‘read’ | ‘print’ | ‘call’ | ‘while’ | ‘if’ | ‘assign’ | ‘variable’ | ‘constant’ | ‘procedure’

suchthat-cl : ‘such that’ relRef

 <br></br>

relRef : Follows | FollowsT | Parent | ParentT | UsesS | UsesP | ModifiesS | ModifiesP

Follows : ‘Follows’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

FollowsT : ‘Follows\*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

Parent : ‘Parent’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

ParentT : ‘Parent\*’ ‘(’ stmtRef ‘,’ stmtRef ‘)’

UsesS : ‘Uses’ ‘(’ stmtRef ‘,’ entRef ‘)’

UsesP : ‘Uses’ ‘(’ entRef ‘,’ entRef ‘)’

ModifiesS : ‘Modifies’ ‘(’ stmtRef ‘,’ entRef ‘)’

ModifiesP : ‘Modifies’ ‘(’ entRef ‘,’ entRef ‘)’

Note: It is semantically invalid to have ‘\_’ as the first argument for Modifies and Uses because it is unclear whether ‘\_’ stands for a statement or a procedure. 

 <br></br>

pattern-cl : ‘pattern’ syn-assign ‘(‘ entRef ‘,’ expression-spec ’)’ 

// syn-assign must be declared as synonym of assignment (design entity ‘assign’).

expression-spec :  ‘"‘ expr’"’ | ‘\_’ ‘"’ expr ‘"’ ‘\_’ | ‘\_’

expr: expr ‘+’ term | expr ‘-’ term | term

term: term ‘\*’ factor | term ‘/’ factor | term ‘%’ factor | factor

factor: var\_name | const\_value | ‘(’ expr ‘)’

var\_name: NAME

const\_value : INTEGER

<br></br>

**Notes:**
1. PQL is case-sensitive. The grammar shows the accepted casing for the keywords of the language. Due to case-sensitivity, synonyms “abc” and “Abc” are two different synonyms.
2. Spaces (including multiple spaces and tabs, or no spaces) can be used freely in PQL. For example, tokenizer should recognize three tokens ‘x’, ‘+’ and ‘y' in any of the following three character streams: 
    * x+y, x + y, x +y

With respect to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), a few examples of simple questions that can be translated into PQL queries follow:

### a Queries with no such that and pattern clause

**Q1. What are the procedures in the program?**

_procedure p;_

_Select p_

The declaration “procedure p” refers to entities of type procedures found in the SIMPLE program that is analyzed. This query returns as a result all the procedures in the program. The results are displayed as a list of procedure names.

With respect to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), the results of evaluating the query are:

-- answer: _procedures “main”, “readPoint”, “printResults”, “computeCentroid”_

In your SPA implementation, the format of the result should be a list of strings without quotes (“) and additional words such as “procedures” :

-- answer:  _main, readPoint, printResults, computeCentroid_

The order of the names of the procedures does not matter. Hence, another correct result is: 

-- answer: _printResults, main, readPoint, computeCentroid_

<br></br>

**Q2. What are the variables in the program?**

_variable v;_

_Select v_

The query returns all variable names:

-- answer: _variables “flag”, “count”, “cenX”, “cenY”, “x”, “y”, “normSq”_

In your SPA implementation, the format of the result should be a list of strings without quotes (“) and additional words such as “variables” :

-- answer: _flag, count, cenX, cenY, x, y, normSq_

### b Queries with one such that clause

**Q3. Which statements follow assignment 6 directly or indirectly?**

_stmt s;_

_Select s such that Follows\* (6, s)_

-- answer: _statements #7, #8, and #9_

In your SPA implementation, the format of the result should be a list of statement numbers, without # and words such as “statements” or “stmts”:

-- answer: _7, 8, 9_

**Q4. Which variables have their values modified in statement 6?**

_variable v;_

_Select v such that Modifies (6, v)_

-- answer: _variable “count”_

**Q5. Which variables are used in assignment 14?**

_variable v;_

_Select  v such that Uses (14, v)_

-- answer:  _variables “cenX” and “cenY”_

**Q6. Which procedures modify variable “x”?**

_variable v; procedure p;_

_Select p such that  Modifies (p, “x”)_

-- answer:  _procedures “main”, “computeCentroid” and “readPoint”_

**Q7. Find assignments within a loop.**

_assign a; while w;_

_Select a such that Parent\* (w, a)_

-- answer: _statements #6, #7 and #8_

**Q8. Which is the parent of statement #7?**

_stmt s;_

_Select s such that Parent (s, 7)_

-- answer: _statement #5_

### c Queries with one pattern clause

You may want to find all places in you code that match a code pattern. In such cases you can use pattern clause in a PQL query. The pattern clause for expressions comprises of a synonym name of type variable, the pattern for the left hand side (LHS) of the expression, and the pattern for the right hand side (RHS) of the expression. LHS can be an exact match (a variable name between double quotes), a synonym of type variable, or anything/unrestricted (represented using “\_”).  RHS can be an exact match (expression between double quotes), a partial match (subexpression between double quotes surrounded by “\_”), or anything/unrestricted (represented using “\_”). 

Assuming your SIMPLE source code contains only one procedure with only one assignment (stmt# 1):

1. x = v + x \* y + z \* t

Which of the following patterns match this assignment statement?

_assign a;_

| Pattern PQL query | Returns | Explanation |
|-------------------|---------|-------------|
| Select a pattern a ( \_ , “v + x \* y + z \* t”) | stmt #1 | Exact pattern match |
| Select a pattern a ( \_ , “v”) | none | stmt #1 contains other expression terms other than v |
| Select a pattern a ( \_ , \_“v”\_) | stmt #1 | stmt #1 contains v as part of the expression on the RHS |
| Select a pattern a ( \_ , \_“x\*y”\_) | stmt #1 | stmt #1 contains x\*y as a term on the RHS |
| Select a pattern a ( \_ , \_“v+x”\_) | none | stmt #1 does not contain v+x as a sub-expression on the RHS |
| Select a pattern a ( \_ , \_“v+x\*y”\_) | stmt #1 | stmt #1 contains v+x\*y as a sub-expression on the RHS |
| Select a pattern a ( \_ , \_“y+z\*t”\_) | none | stmt #1 does not contain y+z\*t as a sub-expression on the RHS |
| Select a pattern a ( \_, \_“x \* y + z \* t”\_) | none | stmt #1 does not contain x\*y+z\*t as a sub-expression on the RHS |
| Select a pattern a ( \_ , _“v + x \* y + z \* t”\_) | stmt #1 | stmt #1 contains v+x\*y+z\*t as a sub-expression on the RHS |

All sub-expressions in pattern matching an expression are sub-trees in the [AST](#31-abstract-syntax-tree-ast-for-simple-programs).

As such, all subexpressions for stmt# 1 are:

* x, y, z, t, v
* v, x \* y, z \* t,
* v +x \* y,
* v + x \* y + z \* t

Another way to identify a sub-expression is to use brackets, and every bracket is a sub-expression:

1. x = (((v) + ((x) \* (y))) + ((z) \* (t)))

Do not forget that expression in SIMPLE are left-associative (by [CSG](#23-syntax-grammar-of-simple)).

With reference to [Code 5](#code-5-simple-program-used-to-explain-basic-relationships-and-basic-pql-queries), the following questions can be translated into PQL queries:

**Q9. Find assignments that contain expression count + 1 on the right hand side**

_assign a;_

_Select a pattern a ( \_ , “count + 1”)_

-- answer: _statement #6_

**Q10. Find assignments that contain sub-expression cenX \* cenX on the right hand side and normSq on the left hand side**

_assign a;_

_Select a pattern a ( “normSq” , \_“cenX \* cenX”\_)_

-- answer: _statement #14_

Same query can be written using a different variable name:

_assign newa;_

_Select newa pattern newa ( “normSq” , \_“cenX \* cenX”\_)_

-- answer: _statement #14_

### d Queries with one pattern clause and one such that

**Q11: Find while loops with assignment to variable “count”**

_assign a; while w;_

_Select w such that Parent\* (w, a) pattern a (“count”, \_)_

-- answer: _statement #5_

**Q12. Find assignments that use and modify the same variable**

_assign a; variable v;_

_Select a such that Uses (a, v) pattern a (v, \_)_

-- answer: _assignments #6, #7, #8, #12, and #13_

Note that many questions can be correctly translated in multiple ways into PQL. Moreover, results returned by a query must satisfy all conditions (clauses) of the query at the same time. Changing the order of conditions (clauses) in a query does not change the query result; but changing the order of conditions may affect query evaluation time. For example: <!-- TODO: is it meant to end here? -->

**Q13: Find assignments that use and modify the variable “x”**

_assign a; while w;_

_Select a  pattern a (“x”, \_) such that Uses (a, “x”)_ 

or

_Select a such that Uses (a, “x”) pattern a (“x”, \_)_

-- answer: _none_

**Q14:  Find assignments that are nested directly or indirectly in a while loop and modify the variable “count”**

_assign a; while w;_

_Select a such that Parent\* (w, a) pattern a (“count”, \_)_

or

_Select a pattern a (“count”, \_) such that Parent\* (w, a)_

-- answer: _statement #6_

The format of the result returned by PQL queries is summarized below:

| Select | Should return |
|--------|---------------|
| Statement <br> (stmt / read / print / call / while / if / assign) | Statement number |
| Variable | Name (no need to use “”) |
| Procedure | Name (no need to use “”) |
| Constant | Constant value |
| Empty result (no entities matching the query) | On paper, keyword “none” <br> In your SPA implementation, do not populate the list of results with any values (not even keyword “none”) |

## 4.2 Advanced Query Language

Details will be added in the Full (Basic + Advanced) SPA requirements. 
