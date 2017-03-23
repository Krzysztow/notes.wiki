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
* During template type deduction, arguments that are array or function names decay to pointers, unless they’re used to initialize references.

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

        h(x);                    // x is lvalue, so T is int&,
                                 // param's type is also int&

        h(cx);                   // cx is lvalue, so T is const int&,
                                 // param's type is also const int&

        h(rx);                   // rx is lvalue, so T is const int&,
                                 // param's type is also const int&

        h(27);                   // 27 is rvalue, so T is int,
                                 // param's type is therefore int&&
        template<typename T>
        void p(T param);         // param is now passed by value

        p(x);                // T's and param's types are both int

        p(cx);               // T's and param's types are again both int

        p(rx);               // T's and param's types are still both int

# Item 2 `auto` type deduction:

This deduction is most of the time same as in Itme 1. Deduced type is T. Declaration of the variable (type specifier) corresponds to ParamType.

The difference is for initializer lists. 

    auto x3 = { 27 };    // deduced to be initializer_list<int>
    auto x4{ 27 };       // ditto

Whereas for templates:

    f({ 11, 23, 9 });         // error! can't deduce type for T


# Item 5 Use `auto`:
* Avoids uninitialized variables
* Limits verboseness of variable declarations
* Can directly hold closures (no need for std::functions, which e.g. might take more space (instantiation of the template) it has fixed size, which might be even less than needed -> constructor will allocate more space)
* Gets rid of `type shortcuts`, e.g. `std::vector<int> v; uint32_t s = v.size()`, because std::vector::size_type not necessarily is uint32_t (portability)
* Limits unintended copies of objects, implicit conversions, e.g. `std::unordered_map<std::string, int> m; for (const std::pair<std::string, int>& r : m) {...}`, as the pair should be of `const std::string`.
* Might help in refactoring (type updates automatically)
* **BUT** sometimes type deduction is wierd...

# Item 6 Explicitly typed initializer idiom for auto is sometimes necessary:
* Be ware if expression assigned to `auto` returns some proxy type. E.g. `std::vector<bool>::operator[](int)` which returns `std::vector<bool>::reference`
* The idiom also expresses desired conversions, e.g. `double foo(); auto = static_cast<float>(foo());`

# Item 7: Brace (Uniform) Initialization:
 Widget w1;            // call default constructor
 Widget w2 = w1;       // not an assignment; calls copy ctor
 w1 = w2;              // an assignment; calls copy operator=

Brace initialization may be used in most of the places. Also it prevents implicit narrowing. 
If the class defines initializer list constructor, this one will be used, unless following is used `Widget({})`.