# Item 1 Type Deduction:
Considered template function:

    template<typename T>
    void f(ParamType param);

A call:

    f(expr);

The type deduced for T is dependent not just on the type of expr, but also on the form of ParamType:
* ParamType is a pointer or reference type, but not a universal reference
 * If expr’s type is a reference, ignore the reference part.
 * Then pattern-match expr's type against ParamType to determine T.
* ParamType is a universal reference.
* ParamType is neither a pointer nor a reference.

Examples:
        template<typename T>
        void f(T& param);       // param is a reference
        int x = 27;             // x is an int
        const int cx = x;       // cx is a const int
        const int& rx = x;      // rx is a reference to x as a const int

        f(x);                   // T is int, param's type is int&
        f(cx);                  // T is const int,
                                // param's type is const int&
        f(rx);                  // T is const int,
                                // param's type is const int&

        template<typename T>
        void g(const T& param);  // param is now a ref-to-const

        g(rx);                   // T is ***int***, param's type is const int&