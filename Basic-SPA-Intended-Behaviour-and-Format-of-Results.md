* [SPA Behaviour](#spa-behaviour)
* [Format of Results](#format-of-results)

# SPA Behaviour

It is crucial to take note that SPA should not answer any queries if SPA detects an invalid source program (both syntactically and semantically).

Otherwise, queries should be answered according to the [required format of results](#format-of-results).

# Format of Results
The format of the result returned by PQL queries is summarized below:

| Select | Should return |
|--------|---------------|
| Statement <br> (stmt / read / print / call / while / if / assign) | In SPA implementation, return an array of statement numbers in string format (no need to use "").<br> On paper, list down the statement numbers seperated by commas e.g. `1, 2, 3` |
| Variable | In SPA implementation, return an array of variable names in string format (no need to use "").<br> On paper, list down the variable names separated by commas e.g. `x, y, z`|
| Procedure | In SPA implementation, return an array of procedure names in string format (no need to use "").<br> On paper, list down the variable names separated by commas e.g. `main, computeCentroid`|
| Constant | In SPA implementation, return an array of constant values in string format (no need to use "").<br> On paper, list down the constant values separated by commas e.g. `0, 1, 100`|

For **syntactically invalid queries**, do not populate the list of results with any values (not even the keyword `none`). On paper, state `Invalid Query` as your answer, together with the reason why.

Examples of syntactically invalid queries are as follows:
```
variable v;
Select v;
```
```
variable v;
select v
```

For **semantically invalid queries**, do not populate the list of results with any values (not even the keyword `none`). On paper, state `none` as your answer.

Examples of semantically invalid queries are as follows:
```
variable v;
Select v such that Uses(_, v)
```
```
stmt s;
Select s pattern s(_, _)
```
