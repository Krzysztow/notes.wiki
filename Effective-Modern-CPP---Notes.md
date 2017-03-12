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
 * If expr is an lvalue, both T and ParamType are deduced to be lvalue references. That’s doubly unusual. First, it’s the only situation in template type deduction where T is deduced to be a reference. Second, although ParamType is declared using the syntax for an rvalue reference, its deduced type is an lvalue reference.
 * If expr is an rvalue, the “normal” (i.e., Case 1) rules apply.
* ParamType is neither a pointer nor a reference (pass by value):
 * As before, if expr’s type is a reference, ignore the reference part.
 * If, after ignoring expr’s reference-ness, expr is const, ignore that, too. If it’s volatile, also ignore that. (volatile objects are uncommon. They’re generally used only for implementing device drivers. For details, see Item 40.)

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

        template<typename T>
        void h(T&& param);       // param is now a universal reference

        int x = 27;              // as before
        const int cx = x;        // as before
        const int& rx = x;       // as before

        h(x);                    // x is lvalue, so T is int&,
                                 // param's type is also int&

        h(cx);                   // cx is lvalue, so T is const int&,
                                 // param's type is also const int&

        h(rx);                   // rx is lvalue, so T is const int&,
                                 // param's type is also const int&

        h(27);                   // 27 is rvalue, so T is int,
                                 // param's type is therefore int&&

        int x = 27;          // as before
        const int cx = x;    // as before
        const int& rx = x;   // as before

        f(x);                // T's and param's types are both int

        f(cx);               // T's and param's types are again both int

        f(rx);               // T's and param's types are still both int