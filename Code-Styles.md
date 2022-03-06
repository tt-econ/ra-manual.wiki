We store code in git repositories. The current [template](http://github.com/ttecon/template) we use for our repositories is here. The [Wiki](https://github.com/ttecon/template/wiki) for the template summarizes the detailed procedures we follow for organizing and running repositories.

A few key principles from the template:

- Repositories are organized into self-contained modules
- Each module can be run independently, declares its inputs and external dependencies, and clearly separates inputs from outputs
- Each module has a make script that runs its steps from beginning to end
- The make script must be run to completion before any commit or merge to master/main

## Be a good code citizen

Team members should take the time to improve code they are modifying or extending even if they did not write it themselves. A core of good code plus a long series of edits and accretions equals bad code. The problem is that the logical structure that made sense for the program when it was small no longer makes sense as it grows. It is critical to regularly look at the program as a whole and improve the logical structure through reorganization and abstraction. Programmers call this “refactoring.” Even if your immediate task only requires modifying a small part of a program, we encourage you to take the time to improve the program more broadly. At a minimum, you should guarantee that the code quality of the program overall is at least as good as it was when you started. A resource on how to implement refactoring can be found [here](https://refactoring.guru/refactoring/).

## Keep it short

No line of code should be more than 100 characters long. All languages we work in allow you to break a logical line across multiple lines on the page (e.g, using `///` in Stata or `...` in Matlab). You may want to set your editor to show a “margin” at 100 characters.

Functions should not typically be longer than 200 lines.

Use code organization, functions, and variable names to make code self-explanatory. Do not rely on excessive commenting, which can be easily outdated. Comments should be reserved to clarify the logic behind code decisions when not apparent.

## Use white space and indents to make code scannable

Carriage returns should separate blocks of related commands. Major sections of code can be separated with two carriage returns.

Use spaces rather than tab characters to indent. Many editors automatically insert spaces when you press tab. Others allow this as an option.

Commands inside functions or loops should be indented four spaces.

The first row of every function definition should start at zero indent. Do not use indents to indicate levels of the functional hierarchy (functions, sub-functions, sub-sub-functions, etc.)

Logical lines broken across multiple rows (e.g, using `///` in Stata or `...` in Matlab) should be indented two spaces and aligned vertically for clarity. E.g.,

```{.R}
var inset = {  
  top:    10,   
  right:  20,   
  bottom: 15,   
  left:   12 
};
```

or

```{.R}
function [data, options] = format_raw_data(
  str dataset_name,
  int population,
  double density,
  struct options,
)
```

Equals signs, arithmetic operators, etc. should be padded with spaces where it improves clarity. Function arguments should be separated with a space after the comma:

```{.R}
my_function(x, y, z)
```

rather than

```{.R}
my_function(x,y,z)
```

By default, use this form for braces defining blocks of code

```{.R}
for i = 1:5 {
    ...
}
```

rather than this form

```{.R}
for i = 1:5 {
    ...
    }
```

A large number of related commands that suggests a tabular format should be aligned vertically for easy scanning. E.g.,

```{.R}
cats                  = 10;
dogs                  = 4;
tyrannosaurus_rexes   = 1;
pigeons               = 2;
pigs                  = 8
dragons               = 25;
other_animals         = 5;
```

## Order functions for linear reading

Remember to order functions for linear reading. E.g.,

```{.R}
function main
    [code that calls func_I and func_II]
function func_I
    [code that calls func_1]
function func_1
    [...]
function func_II
    [code that calls func_2]
function func_2
    [...]
```

The alternative ordering would be by function hierarchy: `main`, `func_I`, `func_II`, `func_1`, `func_2`. This arrangement makes the levels at which the different functions live clearer but is harder to read linearly. It is possible that a script is so long, and has so many levels of functional hierarchy, that nobody would ever read it linearly. In this case, one could argue that arranging by level makes more sense. But the correct response, in this case, is usually to break the script into multiple files and preserver the property that each individual file can be read beginning-to-end.

## Style guides

We use a 4-space indentation standard for code editors.

Language-specific style guides:
- [Python](https://github.com/ttecon/ra_manual/wiki/Python)
- [R](https://github.com/ttecon/ra_manual/wiki/R)
- [Stata](https://github.com/ttecon/ra_manual/wiki/Stata)
- [C](https://github.com/ttecon/ra_manual/wiki/C)