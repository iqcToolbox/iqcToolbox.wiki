# Introduction
This style guide should be followed for the `iqcToolbox`.  It is drawn in part from [Richard Johnson's style guide](https://www.mathworks.com/matlabcentral/fileexchange/46056-matlab-style-guidelines-2-0) and [this wiki](https://sites.google.com/site/matlabstyleguidelines/home?authuser=0).

# Documentation
- Each function should have a [help block](https://www.mathworks.com/help/matlab/matlab_prog/add-help-for-your-program.html) explaining the different call methods, the types and meanings of the input and output arguments, and the general purpose/workings of the function.
  - Note that the help blocks of 2nd/3rd/4th/etc. functions in an m-file are not retrievable via MATLAB's `help` command.  Regardless, help blocks should be written out for those functions
  - In addition to the necessary components of a help block, the help blocks for classes should include a list of the member functions and member variables in that class.
- Each m-file, immediately below the first help block, should include a license/disclosure statement 
- Each m-file, at the end of the file, should include the file's revision history.
   - Each entry in the revision history should begin with a date, the author of the change and a method of contacting the author, and a brief one sentence description of the change.
   - If the revision history becomes very long, it may be truncated, with the oldest entry to the truncated history referring to a git commit hash from which the history succeeds. 
   - It would be ideal to use a tool interfacing with git's commit history to auto-edit the revision history.

# Comments
- Comments should be used frequently, highlighting the "how" or "why" of the code over the "what"
- Comments should appear directly above the pertinent code
- Comments should be indented to the same degree as the pertinent code
- Comments should begin with a blank space immediately after the `%`, followed by a capital letter

# Layout
- Content should be no greater than 80 columns
- Lines should be split [gracefully](https://sites.google.com/site/matlabstyleguidelines/layout-documentation/layout#h.p_ID_38)
- Indentation should be consistent with the MATLAB Editor
- One line of code should only contain one executable statement
   - Exceptions may be made for brief `if`, `for`, or `while` statements
- Whitespace should couch binary operators (i.e., `a*b` should be `a * b`)
- Whitespace should follow commas and, for multi-statement lines, semicolons
- Parentheses may be directly adjacent to their enclosed symbols (i.e., `function a = demo( b )` should be `function a = demo(b)`)
- Colons may be directly adjacent to symbols (i.e., `matrix(1 : 3, 1 : 3)` may be `matrix(1:3, 1:3)`. 
- Logical groups of statements within a block should be separated by one blank line
- Larger "sections" of code should be separated with the double comment symbol followed by a brief statement (i.e. `%% Solving optimization problem`)
- Use multiple lines and alignment when it enhances readability
- All statements should end with a `;`


# Naming convention
- Interpretable names should be favored over brief ones (i.e. `processImage(...)` instead of `procIm(...)`)
  - Informative abbreviations may be made when the name is too long (i.e. `nonlin_opt_prob` is a good alternative to `nonlinear_optimization_problem`)
  - Exceptions may be made when directly superseding existing MATLAB functions (e.g. `max(...)`, `gcd(...)`, etc.)
  - Well-known or common acronyms may be used, but they should be defined in the help blocks of the m-file that uses them
- Acronyms should not change the expected upper/lower case of the name (e.g., `lft_uncertainties` instead of `LFT_uncertainties`, or `iqcAnalysis(...)` instead of `IQCAnalysis(...)`

## Variables
- Variables should follow the snake_case convention (e.g. `compute_time` instead of `computetime` or `computeTime`)
- Avoid using a keyword as a variable name. This can be checked via the command `iskeyword`
- Integer variables defining dimensions should be prefixed with "dim" (e.g. `dim_input` instead of `m`, or `dim_state` instead of `n`).
- If a variable is intended to be constant throughout the script, it may be indicated by using all uppercase and underscoring to separate words (i.e. `CUTOFF_FREQUENCY`).
- Parameter structures should be prefixed with "params" (e.g. `params_solver`, `params_multiplier`, etc.)

## Functions
- Functions should follow the camelBack convention (i.e. `processed_image = processImage(raw_image)`)
- Avoid prefixing with "set" and "get" (set/get class methods are prepended with "set." or "get.")
- Use "init" to prefix functions which initialize structures, parameters, etc. (e.g. `initProbParams`). Note that MATLAB syntax requires that a different naming convention for class constructors that precludes using the "init" prefix.
- Checks should be made to ensure the function name is not shadowing another function name
  - If shadowing is intentional, note it in the help block

## Strings vs Chars
- Avoid use of strings, use 1 x N char arrays instead
- When comparing chars, utilize `strcmp` rather than `==`
- Note that, because MATLAB documentation prior to 2016 referred to char arrays as strings, the toolbox documentation may also refer to strings.  These references are to be regarded as referring to 1 x N char arrays 

# Coding practices
- An m-file should typically define one function or class
  - The only exception is if the subfunction is only used by the primary function
- Parameters should be described in structures, not arrays or cells (e.g. `param_solver.max_iteration = 1; param_solver.warm_start = true` instead of `param_solver{1} = {1}; param_solver{2} = true`)
- When defining variables representing boolean information, use `true` or `false` rather than `1` or `0`
- Long conditional expressions should be avoided; introduce meaningful temporary logical variables instead
- Avoid defining the `if` clause with atypical cases (e.g. use `if (~error)` instead of `if (error)`)
- Variables representing floating-points should always be defined with a period, followed or preceded by a 0 (e.g., `0.5` instead of `.5`, and `5.0` instead of `5`) 
- Avoid global variables.
- Initialize large or memory-intensive cells and arrays before defining their elements in loops:
```
uncertainties = cell(2,5)
for i = 1:2
   for j = 1:5
      uncertainties{i,j} = ...;
   end
end
```
   - Cells should be initialized with `cell(...)`
   - Arrays should be initialized with `nan(dim_x, dim_y, ...)`
- Care must be made when using `i`, `j`, and `k` for loop index variables. If using a while loop, ensure that the index variables are appropriately initialized prior to the loop:
```
i = 1;
while (i <= 10)
 statements;
end
```
- Use `validateattributes(obj, 'class', {'prop1', 'prop2', ...}, mfilename)` to check correctness of inputs
- Use `assert(condition, 'errId', 'msg')` to check more complicated conditions
- When throwing errors, `errId` shall be specified as `Class:Function`, or just `Function:Function` if not thrown in a class