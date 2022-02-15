* [Select Clause](#select-clause)
* [Such-that Clauses](#such-that-clauses)
* [Pattern Clauses](#pattern-clauses)
* [With Clauses](#with-clauses)
* [Multi-clause Queries](#multi-clause-queries)

# Select Clause

The Select clause can now specify the following results to be returned:
1. Single return values (discussed in [Basic SPA requirements](Basic-SPA-Example-Queries#queries-with-no-such-that-and-pattern-clause)).
2. Multiple return values
3. BOOLEAN value

For multiple return values, the query reports any results for which there exists a combination of synonym instances satisfying all the conditions specified in such-that, pattern and with clauses.

For BOOLEAN, the query reports `TRUE` if:
* There are no constraints in the query, or
* There exists a combination of synonym instances satisfying all the conditions specified in the query;

`FALSE` otherwise.

Queries should adhere to format of results introduced in [Basic SPA requirements](Basic-SPA-Intended-Behaviour-and-Format-of-Results#format-of-results) and [Advanced SPA requirements](Advanced-SPA-Format-of-Results).

# Such-that Clauses

There are [new design abstractions](Advanced-SPA-More-Design-Abstractions) to be considered as discussed in previous sections.

# Pattern Clauses

There is now three types of pattern clauses:
1. Assign pattern clauses (discussed in [Basic SPA requirements](Basic-SPA-Example-Queries#queries-with-one-pattern-clause))
2. While pattern clauses
3. If pattern clauses

In while and if patterns, we are looking at matching control variables.
A control variable is a variable that is used in the conditional expression of a container statement.

While pattern and if pattern has 2 arguments and 3 arguments within the parenthesis respectively.
* Similar to assign pattern, the first argument within the parenthesis can only be:
    * variable synonym
    * wildcard `_`
    * variable name in quotes
* The second (and third) argument can only be a wildcard `_`.

**Example:**
##### Code 13
```
procedure p {
1.  if (1 == 2) then {
2.      while (3 == 4) {
3.          x = 1; } }
    else {
4.      if (x == 1) then {
5.          while (y == x) {
6.              z = 2; } }
        else {
7.          y = 3; } } } }
```

The following queries will yield these answers:

`if ifs; while w;`

* `Select ifs pattern ifs(_,_,_)` will return `4`, as only stmt `4` is a if statement uses variable(s) in conditional expression
* `Select w pattern w(_,_)` will return `5` as only stmt 5 is a while statement uses variable(s) in conditional expression
* `Select <ifs, v> pattern ifs(v,_,_)` will return `4 x`
* `Select <w, v> pattern w(v,_)` will return `5 x, 5 y`

# With Clauses

This is a new type of clause that compares [attribute values](Basic-SPA-SIMPLE-Programming-Language#abstract-syntax-grammar-asg).

```
procedure.procName, call.procName, variable.varName, read.varName, print.varName: NAME

constant.value: INTEGER

stmt.stmt#, read.stmt#, print.stmt#, call.stmt#, while.stmt#, if.stmt#, assign.stmt#: INTEGER
```

# Multi-clause Queries
Note that a query can now contain any number of such-that, pattern and with clauses.

* Clauses can be swapped without changing the meaning of the query.

* `and` can be used to connect clauses of the same type.

The following queries are the same: `assign a; while w;`
* `Select a such that Modifies (a, "x") and Parent* (w, a) and Next* (1, a)`
* `Select a such that Parent* (w, a) and Modifies (a, "x") such that Next* (1, a)`
* `Select a such that Next* (1, a) such that Parent* (w, a) and Modifies (a, "x")`

The following queries are the same: `assign a; while w;`
* `Select a pattern a ("x", _) such that Parent* (w, a) and Next* (1, a)`
* `Select a such that Parent* (w, a) and Next* (1, a) pattern a ("x", _)`
* `Select a such that Next* (1, a) such that Parent* (w, a) pattern a ("x", _)`

However, the following queries are syntactically incorrect. `and` should not be used to connect or introduce clauses of different types. E.g.: `assign a; while w;`
* `Select a such that Parent* (w, a) and Modifies (a, "x") and such that Next* (1, a)`
    * There is usage of `and` and `such that` together before `Next* (1, a)`.
* `Select a such that Parent* (w, a) and pattern a ("x", _) such that Next* (1, a)`
    * There is usage of `and` and `pattern` together before `a ("x", _)`.
* `Select a such that Parent* (w, a) pattern a ("x", _) and Next* (1, a)`
    * There is usage of `and` to connect a pattern clause `a ("x", _)` and such-that clause `Next* (1, a)`.
