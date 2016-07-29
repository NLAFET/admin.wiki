About this guide
================

This guide is somewhat based on the
[ICL C/C++ coding guidelines](https://bitbucket.org/icl/guides/wiki/icl_style_guide) and
[Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html). However it has been specialised to Fortran.

Other notable sources of best software engineering practices include:

* [JSF Air Vehicle C++ Coding Standards](http://www.stroustrup.com/JSF-AV-rules.pdf),
* [Code Complete](http://cc2e.com) by Steve McConnell,
* [Source codes of the Trilinos project](https://trilinos.org),
* [Microsoft .Net Guidelines](https://msdn.microsoft.com/en-us/library/ms229042(v=vs.110).aspx),
* [Linux Kernel Coding Style](https://www.kernel.org/doc/Documentation/CodingStyle).

Some conventions introduced in this guide originate from:

* NVIDIA CUDA,
* Intel MKL,
* Microsoft.

This guide is created using Markdown.
For Markdown documentation consult:

* http://daringfireball.net/projects/markdown/,
* https://en.wikipedia.org/wiki/Markdown,

General Guidelines
==================

* Be consistent in your own code.
* Follow the conventions already established by the project.
* If you spot inconsistencies, fix them.
* Break rules if it helps readability. This is only a guide.

> Established projects may already have their
> conventions. In most cases, existing project conventions override conventions
> in this guide. Unless, you can fix bad practices in an existing project by consistently
> applying a better convention across the entire source code, a task that can sometimes
> be automated.
>
> Definitely follow this guide if starting a new project or a prototype.

Standard Compliance
===================

Fortran codes should be compliant with a subset of the Fortran 2008 standard. Generally a feature should only be used if it has been supported by all major compilers (at least gfortran and ifort) for at least three years.

At the time of writing, the following are definitely permitted above and beyond Fortran 95:
* Fortran 2003 C interoperability features
* allocatable array extensions (TR15581)
* ISO_FORTRAN_ENV
* import statement
* intrinsic Modules
* procedure pointers
* pointer intent
* allocatable scalars
* transferring an allocation
* kind parameters on intrinisics
* type extensions and select type

Modules
=======

All code should be contained in modules (unless it is the main program itself). Modules should use `implicit none`, and default to private such that only explicitly exported symbols are visible to the user. As such module boilerplate should be something like this:

```
#!fortran

    module foo
      use something_else
      implicit none

      private
      public :: my_exported_subroutine, my_exported_type

      ...
    end module foo
```

Code should not use the `include` command.

Using other Modules
-------------------

Use the following order, alphabetic within a category:

* intrinsic modules, explicitly marked as such (e.g. `use, intrinsic :: iso_c_binding`),
* other libraries' modules,
* your own modules.

If only a small number of symbols are imported, list them explicitly with an `only` clause

For example, the use section might look like this:

    module foo
      use, intrinsic :: iso_c_binding
      use omp_lib
      use nlafet_mymodule, only : myroutine1, myroutine2
      implicit none

      ...
    end module foo

You should use all the modules that define the symbols you rely upon.
If you rely on symbols from module `bar`, do not count on the fact that you used module `foo`
which (currently) uses module `bar` (defaulting to private should mean this doesn't work anyway!).
Use `bar` explicitly.

Scoping
=======

Static and Global Variables
---------------------------

Do not use global or module variables without very careful thought to thread safety. Module parameters (constants) are OK. Never use `COMMON` blocks.

Classes
=======

Modern Fortran supports object orientation. Compiler support can be spotty, so think carefully whether you need to use it, and if you do, test carefully across a range of compilers and versions.

Functions
=========

* Write short functions.
  If possible, write functions that fit on one screen.
  If a function exceeds about 50 lines, think about whether it can be broken up
  without harming the structure of the program.

* Ensure all parameters have an explicit `intent` (if they are not explicitly passed by value).

* Use generic interfaces where it makes sense.

Parameter Ordering
------------------

Place all input-only parameters before any output parameters.
In particular, do not add new parameters to the end of the function
just because they are new; place new input-only parameters before the output parameters.
(But do not break user-visible interfaces!)

Use the following ordering of parameters:

* library handle/context,
* data layout specifier,
* input parameters,
* output parameters,
* flags.

Place array size before the memory pointer.

Other Fortran Features
==================

* Use the following notations for literal values:
  `1` for default integers and `1.0` for default reals. These default types are typically 32-bit but may vary depending on compiler and flags. For non-default kinds (eg long integers and double precision) declare a parameter (such as `integer, parameter :: long = selected_int_kind(18)`) or use iso_fortran_env and declare literals using trailing underscore notation, e.g. `1_long` or `1.0_wp`.

Integer Types
-------------

Most of the time, use the default `integer` type and safely assume that it is at least 32 bits.
Do not assume that it is more than 32 bits, though.
If you need any other integer type than `integer`, use a precise-width integer type
from `ISO_FORTRAN_ENV` such as INT64, or a type from `ISO_C_BINDING` if that isn't good enough. In some cases involving legacy code, using `selected_int_kind(18)` is fine, though less explicit so avoid in new code. Always use an explicitly 64-bit kind for indexing into large arrays.

Do not use a larger type than default `integer` for a variable, just because it will be used
in an intermediate calculation that may overflow, such as address calculation.
Use explicit casts all address arithmetic that may overflow.
Declare variables only of the size required for the maximum value the variable
may store. Also, do not use integer types shorter than default `integer` unless specifically
required, e.g., to minimize the memory footprint of a large array.

64-bit Addressing
-----------------

In numerical codes, the need for using 64-bit variables to index arrays is rare,
but the chance of the memory offset not fitting in 32 bits is high. Therefore:

* Always use a cast to `INT64` when indexing large arrays involves
  arithmetic operations.

> Generally, we assume the matrix dimensions can be passed as 32-bit default `integer`,
> only the offset (i + j * lda) needs to be computed as 64-bit.
> So, we can use the 32-bit BLAS/LAPACK interface.
> One place this fails is passing `lwork`, if it needs O(m * n) workspace,
> which it does for the `syev` and `gesvd` routines.

Preprocessing Macros
--------------------

Do not use macros.

Concurrency
===========

* OpenMP is the preferred way of multithreading. Avoid coarrays.
  Do not refrain from using recent features. The bottom line is: if it is
  supported in gfortran and ifort, it is okay to use.

* If you need something not offered by OpenMP, write it in C/C++ instead.

Naming
======

* Fortran is case InSenSiTiVE. Humans and search functions are often not. Be consistent with your case.

* Use abbreviations within reason. Follow common conventions.
  Name a variable `retval` rather than `return_value`.

* There are no special requirements for global variables,
  which should be rare anyway, but if you use them, consider prefixing them
  with `g_` or some other marker to easily distinguish it from local variables.

File Names
----------

Most projects already have a convention.
Follow the project's convention.

In Fortran he file name should match the module name. Parts of the name inherent in the directory structure may be omitted.
Consider using the convention:
`<package>/<module>`,
e.g., `spsldlt/some_module.f90`.

Use `.f90` extension only, as .f can cause problems if source code is not FORTRAN 77.

Type Names
----------

* In C++ use Pascal case for class names, e.g., `MyExcitingClass`.

* Use camel case for type names followed by `_type`, e.g., `myExcitingType_type`.

Variable Names
--------------

* The names of variables and data members are all lowercase,
  with underscores between words.
  For instance:

    - `a_local_variable`,
    - `a_struct_data_member`.

Constant Names
--------------

Use UPPERCASE for constants, i.e., `integer, parameter :: BLOCK_SIZE`.

Function Names
--------------

Use snake case for subroutine and function names,
e.g., `my_awesome_function`, `my_awesome_subroutine`.

Module Names
---------------

Module names use snake case and must start with library and package names as Fortran lacks namespacing for such,
e.g. `nlafet_spsldlt_analyse`.

Macro Names
-----------

1. Do not use macros.

2. If you really need to use a macro, see 1.

Comments
========

* Comment your code heavily, but do not state the obvious.

* If a comment is a sentence, start with a capital letter and end with a period.

* If a comment is not a sentence, start with a small letter and do not end with a period.

* Start each file with a boilerplate.

Function Comments
-----------------

Use Doxygen (`!>`) for function comments:

* Start with `@brief`,
* Follow with extended description if necessary, indented one more space
  than `@`.
* Follow with parameters,
* Follow with return values,
* Separate the name of the parameter from the description with a dash,
* Do not capitalize the description,
* Do not follow with a period.

```
#!fortran

!>
!> @brief Solves a complex problem.
!>
!>  Uses such and such algorith
!>  with such and such properties.
!>
!> @param n - array size
!> @param array - array of input data
!> ...
!> @param result - array of output data
!>
!> @returns error code
!>
```

Use `@retval` for a list of discrete return values.

```
#!fortran

!> @retval  0 - success
!> @retval -1 - failure
```

The descriptions should be declarative ("Solves a problem.")
rather than imperative ("Solve a problem").
This is the convention of Google, and also LAPACK.

If the function does something trivial, just skip the comment.

Variable Comments
-----------------

* Local variables should have names descriptive enough to not require comments.

* Use Doxygen (`///<`) for data members of classes and structures.

Implementation Comments
-----------------------

Use standard C++ (`//`) comments (not Doxygen) for implementation comments.
Put the comments before the codes.
Do not use inline comments. They make the code harder to read and make it hard
to respect the 80-characters line limit.

TODO Comments
-------------

Use the Doxygen `@todo` tag for code that is temporary, a short-term solution,
or good-enough but not perfect.

```
#!cpp

// @todo Make it better.
// @todo (Jakub) Make it even better.
// @todo (kurzak@eecs.utk.edu) Make it yet better.
```

Formatting
==========

Line Length
-----------

Each line of text in your code should be at most 80 characters long.

> It is a Google rule and is easier to follow than you may think.
> [Google Style Guide](https://google.github.io/styleguide/cppguide.html#Line_Length)
> gives some good reasons for this rule.

Indentation
-----------

Use only spaces (no tabs), and indent 4 spaces at a time.

Most editors can be configured to insert spaces instead of tabs.
For vim, put these in ~/.vimrc:
```
"set shiftwidth=4
"set softtabstop=4
"set expandtab
```

For emacs, put these in ~/.emacs:
```
(setq-default c-default-style "k&r"
              c-basic-offset 4
              tab-width 4
              indent-tabs-mode nil)
```

For jedit, set Tab width to 4 and check "Soft (emulated with spaces) tabs"

Function Declarations and Definitions
-------------------------------------

Use one of the following styles in declarations and definitions of functions
that don't fit in a single line:

```
#!cpp

ReturnType ClassName::ReallyLongFunctionName(Type par_name1, Type par_name2,
                                             Type par_name3)
{
    DoSomething();
    ...
}
```

```
#!cpp

ReturnType ClassName::ReallyLongFunctionName(
    Type par_name1, Type par_name2, Type par_name3)
{
    DoSomething();
    ...
}
```

```
#!cpp

ReturnType ClassName::ReallyLongFunctionName(
    Type par_name1,
    Type par_name2,
    Type par_name3)
{
    DoSomething();
    ...
}
```

Some points to note:

* Choose good parameter names.
  Try to be consistent with existing codes (e.g., LAPACK) or literature.

* Never omit parameter names in declarations.

* The open parenthesis is always on the same line as the function name.

* There is never a space between the parentheses and the parameters.

* The open curly brace is always on the start of the next line after
  function declaration.
  The exception to the rule are really short functions, e.g., accessors
  in the body of a class.
  If this is the case, then everything can be in a single line
  (if it fits in the 80-characters limit).
  There should be a space between the close parenthesis
  and the open curly brace.

* The close curly brace is either on the last line by itself
  or on the same line as the open curly brace.

Function Calls
--------------

Use one of the following styles when calling functions
that don't fit in a single line:

```
#!cpp

bool result = ReallyLongFunctionName(ReallyLongArguent1,
                                     ReallyLongArguent2,
                                     ReallyLongArguent3);
```

```
#!cpp

bool result = ReallyLongFunctionName(
    ReallyLongArguent1, ReallyLongArguent2, ReallyLongArguent3);
```

```
#!cpp

bool result = ReallyLongFunctionName(
    ReallyLongArguent1,
    ReallyLongArguent2,
    ReallyLongArguent3);
```

```
#!cpp

bool result =
    ReallyLongFunctionName(
        ReallyLongArguent1,
        ReallyLongArguent2,
        ReallyLongArguent3);
```

Functions may have natural line breaking patters, e.g.:

```
#!cpp

cblas_dgemm(
    CblasColMajor,
    CblasNoTrans, CblasNoTrans,
    m, n, k,
    1.0, a, lda,
         b, ldb,
    1.0, c, ldc);
```

Conditionals
------------

The boilerplate for conditionals is:

```
#!cpp

if (condition) {
    ...
}
else if (...) {
    ...
}
else {
    ...
}
```

Note:

* a space between `if` and the opening parenthesis,
* no spaces inside the parentheses,
* the opening curly brace in the same line,
* a space between the closing parenthesis and the opening curly brace,
* closing curly brace in a separate line,
* `else` in the next line after the closing curly brace,
* the opening curly brace of `else` in the same line after a space,
* same goes for `else if`.

Short conditional statements may be written on one line
if this enhances readability.

```
#!cpp

if (x == foo) return bar;
```

This is not allowed when the `if` statement has an `else`.

Curly braces are not required for single-line statements.
However, if one part of an if-else statement uses curly braces,
the other part must too.

Loops
-----

The boilerplates for loops are:

```
#!cpp

for (int i = 0; i < SomeNumber; i++)
    ...

for (int i = 0; i < SomeNumber; i++) {
    ...
}
```

```
#!cpp

while (condition)
    ...

while (condition) {
    ...
}

do {
    ...
} while (condition);
```

Switch
------

The boilerplate for `switch` is:

```
#!cpp

switch (var) {
case 0:
    ...
    break;
case 0:
    ...
    break;
default:
    assert(false);
}
```

If the default case should never execute, simply assert false.

Pointer and Reference Expressions
---------------------------------

No spaces around period or arrow. Pointer operators do not have trailing spaces.
The following are examples of correctly-formatted pointer and reference expressions:

```
#!cpp

x = *p;
p = &x;
x = r.y;
x = r->y;
```

Note that:

* There are no spaces around the period or arrow when accessing a member.
* Pointer operators have no space after the * or &.

When declaring a pointer variable or argument, always place the asterisk
adjacent to the variable name:

```
#!cpp

char *c;
const string &str;
```

Boolean Expressions
-------------------

When you have a boolean expression that is longer than the standard line length,
break lines like this:

```
#!cpp

if (this_one_thing > this_other_thing &&
    a_third_thing == a_fourth_thing &&
    yet_another && last_one) {
    ...
}
```

Note that when the code wraps in this example, both of the && operators
are at the end of the line.
Also note that you should always use the punctuation operators,
such as && and ~, rather than the word operators, such as `and` and `compl`.

Return Values
-------------

Do not needlessly surround the `return` expression with parentheses.
Use parentheses in `return expr`; only where you would use them in `x = expr;`.

```
#!cpp

return result;

return (some_long_condition && another_condition);
```

Preprocessor Directives
-----------------------

The hash mark that starts a preprocessor directive should always be
at the beginning of the line.
Even when preprocessor directives are within the body of indented code,
the directives should start at the beginning of the line.

Class Format
------------

The class boilerplate is:

```
#!cpp

class MyClass {
    friend class FriendClass;

public:
    MyClass(int value) : value_(value), pointer_(NULL) {}
    ~MyClass();

    int getValue() { return value_; }
    int getPointer() { return pointer_; }

    void awesomePublicMethod();
    void anotherPublicMethod();

private:
    void awesomeSecretMethod();
    void anotherSecretMethod();

    int value_;
    int *poiter_;
};
```

Note that:

* The `friend` keyword is indented.
* The `private` and `public` keywords are not indented.
* Except for the first instance, these keywords are preceded by a blank line.
* There are no blank lines after these keywords.
* The `friend` section is first, followed by the `public` section
  and the `private` section.
* In the private section, methods are first, followed by attributes.

> This is the order of the
> [Google Style Guide](https://google.github.io/styleguide/cppguide.html#Class_Format),
> the Trilinos project, and also Doxygen produces documentation
> in this order.
>
> The order of methods is top to bottom, e.g., the deeper in the call tree
> the lower on the list. This applies both to the order of declarations
> and the order or definitions, which should be identical.

Constructor Initializer Lists
-----------------------------

Constructor initializer lists can be all on one line or with subsequent lines
indented four spaces.
The acceptable formats for initializer lists are:

```
#!cpp

    MyClass(int value)
        : value_(value), pointer_(NULL)
    {
        ...
    }

    MyClass(int value)
        : value_(value),
          pointer_(NULL)
    {
        ...
    }
```

In each case the closing curly brace can be in the same line as the opening
curly brace if it fits.

> Initialization list is part of constructor's definition,
> so you need to define it at the same place you define constructor's body.

Namespace Formatting
--------------------

The contents of namespaces are not indented.

When declaring nested namespaces, put each namespace on its own line.

```
#!cpp

namespace nlafet {
namespace spsldlt {

...

} // namespace spsldlt
} // namespace nlafet
```

Horizontal Whitespace
---------------------

* Never put trailing whitespace at the end of a line.
> Trailing whitespace can cause extra work for others editing the same file,
> when they merge.

* Opening curly braces should always have a space before them.

* Semicolons have no space before them.

* Put spaces around the colon in initializer lists.
  The same applies for inheritance if you end up using it.

* For inline function implementations, put spaces between the braces
  and the implementation itself.

* No spaces inside empty parentheses and curly braces.

* Put space after the keyword in conditions and loops.

* `for` loops always have a space after the semicolon,
  and never a space before the semicolon.

* No space before colon in a `switch` case.
  A space after a colon if there's code after it.

* Assignment operators always have spaces around them.

* Other binary operators usually have spaces around them, but it's
  okay to remove spaces around factors.
  Parentheses should have no internal padding.

* No spaces separating unary operators and their arguments.

```
#!cpp

x = 0;

v = w * x + y / z;
v = w*x + y/z;
v = w * (x + z);

x = -5;
++x;
if (x && !y)
    ...
```

* In templates, no spaces inside the angle brackets.
  No spaces between type and pointer.
  C++11 notation for nesting.

```
#!cpp

vector<string> x;

y = static_cast<char*>(x);

vector<char*> x;

set<list<string>> x;
```

Vertical Whitespace
-------------------

* Never use more than a single blank line.

Horizontal Rules
----------------

* Horizontal rules are great.
  Use whatever works for you.
  Be consistent throughout each project.
  Make them 80 characters wide.

```
#!cpp

//------------------------------------------------------------------------------

////////////////////////////////////////////////////////////////////////////////

/******************************************************************************/
```