* [Discover Abstract APIs](#discover-abstract-apis)
* [Suggested Iteration Phases](#suggested-iteration-phases)
* [Testing](#testing)
* [Checklist - Source Processor / PKB](#checklist---source-processor--pkb)
* [Checklist - Query Processing Subsystem](#checklist---query-processing-subsystem)

# Discover Abstract APIs

Refer to [project report template appendix](../raw/main/report-template/report-template.docx).

# Suggested Iteration Phases

At the start, your team can set up an overall plan for the prototype development:
1. Allocate responsibilities to team members

2. Set up communication channels

3. Agree on the development process (E.g. whether or not do mini-iterations)

4. Come up with abstract APIs for the PKB and Query evaluator

Then, your team can:
1. Consider writing system acceptance test cases before development
    * Your SPA prototype should pass these system acceptance tests at the end of the iteration.
    * Each test case should consist of a SIMPLE source code, a set of PQL queries, with test description and their expected results.

2. Develop SPA prototype

3. Run system acceptance tests

4. Write report

You can make use of [sample weekly sprints](../raw/main/sample-weekly-sprints/sample-weekly-sprints-iteration1.docx) to help plan your iteration phases.

# Testing
We will test your SPA at the end of the project using AutoTester. Plan for testing (and other quality controls such as reviews), and let quality control be an integral part of your implementation approach.

* Plan to spend 1/3 of your effort on testing.

* Store your test cases so that you can replay them as needed. Use **AutoTester** for regression testing (automatically replaying system tests).

* Write system acceptance tests before you start development of the SPA prototype.

* Test your Source Processor on a variety of SIMPLE source code.

* Test each type of query conditions (g., Follows, Modifies and pattern) and various combinations of query conditions (e.g., Follows + pattern and Modifies + pattern) that are allowed in the prototype.

* Write unit and integration tests as soon as you start writing code. Some tests may be written even before you write code, based on the given requirements.

# Checklist - Source Processor / PKB

For the source parser:
1. Consider implementing a predictive (recursive descent, top-down) parser, which is the simplest solution for the prototype.

2. Print meaningful error messages and **terminate parser execution** when it encounters the first error in the source program.
    * Query evaluation should not be allowed.
    * Production parsers perform error recovery which allows them to continue parsing after finding an error. Your parser does not have to do error recovery.

3. Use the sample SIMPLE source code from [Downloads](Downloads) to verify that your parser is able to parse a relatively simple source code. Note that a successful parse does not guarantee its correctness.

For generating VarTable:
1. Write concrete VarTable APIs (a public interface for a class implementing VarTable), based on the abstract VarTable APIs.

2. Choose a data representation for VarTable, justify your choice, and implement its public interface operations.

For generating AST / information related to AST:

1. Write concrete AST APIs (a public interface for a class implementing AST), based on the abstract AST APIs.

2. Implement AST generation actions in polynomial time (PTIME).

3. Choose a data representation for AST, justify your choice, and implement its public interface operations.
    *  Consider the need of storing an explicit AST in the PKB. Are there any other data representation that can capture information stored in an AST?

For generating information related to Modifies and Uses relationships between statements:

1. Write concrete Modifies APIs (a public interface for a class implementing Modifies/Uses), based on the abstract Modifies/Uses APIs.

2. Choose a data representation for Modifies, justify your choice, and implement its public interface operations.

3. Repeat the above steps for Uses relationship.

# Checklist - Query Processing Subsystem

1. Write down validation rules for queries.

2. Split Query Processor into Query Preprocessor and Query Evaluator.

    * Query Preprocessor parses and validates each query, and then generates an internal representation (e.g., a query tree) for the query.
    * Query Evaluator receives the internal representation of the query and evaluates it, consulting PKB when necessary.

3. Implement Query Preprocessor in a similar way as the parser for SIMPLE.

4. Implement Query Evaluator.
