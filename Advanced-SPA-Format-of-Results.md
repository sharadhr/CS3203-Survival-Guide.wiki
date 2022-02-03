# Format of Results
The format of the result returned by PQL queries is summarized below:

| Select | Should return |
|--------|---------------|
| BOOLEAN <br> | In SPA implementation, return an array of a single string `TRUE` or `FALSE`.<br> On paper, write either `TRUE` or `FALSE`.|
| Tuple (e.g. `<a, p, s>`)| In SPA implementation, arrange tuple elements separated by space in a string, and return an array of strings.<br> E.g. Return a list of strings where the first element is `3 First 10`, second element is `5 Second 4` etc.<br><br> On paper, arrange tuple elements seperated by space, and separate tuples by comma.<br> e.g. `3 First 10, 5 Second 4`|

For **semantically invalid queries that are selecting BOOLEAN**, populate the list of results with the string `FALSE`. On paper, state `FALSE` as your answer.

Examples of semantically invalid queries that are selecting BOOLEAN are as follows:
```
variable v;
Select BOOLEAN such that Uses(_, v)
```
```
stmt s;
Select BOOLEAN with "First" = s.procName
```
```
stmt s;
Select BOOLEAN with "First" = s.stmt#
```

Otherwise, format of results previously discussed in [Basic SPA requirements](Basic-SPA-Intended-Behaviour-and-Format-of-Results#format-of-results) still holds.
