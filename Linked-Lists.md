## Specifications
1. Must be a custom implementation of a Doubly Linked List (DLL)
2. If a library is used, it should only serve to compare efficiency of the implementation.
   * Efficiency of runtime
   * Efficiency of code-use (readability, maintainability, etc.)
3. Final implementation will print a traversal of the list both forward and backward.

### Ada


### C++
This is my base implementation of the DLL. From here, I will translate the idea across the various languages and output the results of traversing the list.

For comparison, I also tested std::list available in the C++ Standard Library. This provides similar functionality built-in. I'll compare the implementation of this library to the other languages as well (where available). This is also an implementation of a DLL, and as such offers fairly equivalent functionality to our jumping off point.

I'd like to note here that wile working with the template class, I came across some interesting linker issues. As such, there is an additional layer "list-impl.cpp" that explicitly informs the compiler what types to create classes for from our template. It should resolve any issues using any of the types (my demo code only tests int and std::string). This was rather annoying, but there is a great explanation of the issue at hand [here](https://isocpp.org/wiki/faq/templates#templates-defn-vs-decl).

### C#


### COBOL


### D


### Fortran


### Go


### Java


### Objective-C


### Pascal


### Python


### Ruby
