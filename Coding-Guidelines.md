"When a project reaches the point at which no one completely understands the impact that code changes in one area will have on other areas, progress grinds to a halt"

\- Code Complete

* [Fortran Code](https://github.com/MALBECC/lio/wiki/Coding-Guidelines#fortran-code)
* [C and CPP Code](https://github.com/MALBECC/lio/wiki/Coding-Guidelines#c-and-cpp-code)
* [Makefiles](https://github.com/MALBECC/lio/wiki/Coding-Guidelines#makefiles)


# Fortran Code

* **Use the `implicit none` statement in all program units**: main programs, loose subroutines and module scope. Procedures inside modules will automatically inherit it (exception: procedure specifications defined within interface blocks).
* No matter how tempting, try to **avoid initializing variables when declaring them** because they will have the save attribute. Ok for shared unique variables in modules only (data) but it can get messy with, for example, recursive calls...
* Dealing with complex numbers:

`znum = complex( rpart, ipart ) ! will have the same kind as rpart and ipart`

`rpart = real( znum, kind=2 ) ! will have the kind specified`

REMEMBER:
* Fortran has a column major order (it stores in memory first the array of the first index, then the second, etc)

# C and CPP Code

# Makefiles

## Sources
* [Fortran Best Practices](http://www.fortran90.org/src/best-practices.html)
* Modern Fortran: Style and Usage - N. S. Clerman, W. Spector