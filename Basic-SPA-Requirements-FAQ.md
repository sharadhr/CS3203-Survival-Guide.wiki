Q: According to SIMPLE language rules, procedures have no nesting. Does "no nesting" mean that procedures cannot be defined within other procedures, or does it mean something else?

A: Yes. For example,
```
procedure A { 
    procedure B { 
        read num 1; } }
```
is an invalid SIMPLE program.