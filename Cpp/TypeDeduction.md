# Type deduction
[back to index](./INDEX.md)

## decltype

- evaluated during compilation, code inside expression is not evaluated (i.e. function is not called)
- maintains full type, including references
- for expressions:
    - **lvalue** - returns reference `T&`
    - **xlvalue** - returns r-value reference `T&&`
    - **prvalue** - returns type `T`
- `decltype((x))` treats `x` as lvalue expression
