# General

[back to index](.././INDEX.md)

## Misc

- function arguments are evaluated in undefined order
- local objects are destroyed in order reversed to construction
- inline before function return type is only a suggestion, not enforcement

## Deducing this

- first argument must start with keyword `this`
- only for **non-static** member function
- no implicit `this` inside member function (cannot directly access members)
- no static, virtual, or qualifiers
```cpp
struct SmallType {
    int val;

    void print(this SmallType self) {
        std::cout << self.val;
    }
};
```
- useful for perfect forwarding
```cpp
struct Container {
    int data = 23;

    // Explicit object parameter: deduces constness, value category, and derived type
    template <typename Self>
    auto&& get(this Self&& self) {
        return std::forward<Self>(self).data;
    }
};
```
- can often replace **CRTP**
```cpp
struct Base {
    // 'self' is deduced as DerivedA& or DerivedB&
    void interface(this auto&& self) {
        self.implementation();
    }
};

struct DerivedA : Base {
    void implementation() {
        std::cout << "DerivedA implementation\n";
    }
};

struct DerivedB : Base {
    void implementation() {
        std::cout << "DerivedB implementation\n";
    }
};
```

## Return Type Deduction

### Based on returned expression type (since C++14)
- if there are multiple return statements, they must all deduce to the same type
- **virtual functions** and **coroutines** cannot use **return type deduction**
- if the return statement uses a **brace-init-list**, deduction is not allowed

#### Using `auto` return type 

- using `auto/auto&/const auto&` (follows auto type deduction rules):
```cpp
auto& getElemByRef(std::vector<int>& vec, size_t idx) {
    return vec[idx]; // returns int&
}
```

- using `decltype(auto)`:
```cpp
decltype(auto) getElemByRef(std::vector<int>& vec, size_t idx) {
    return vec[idx]; // returns int&
}
```

### Based on expression type (since C++11)

- using `decltype(expr)`:
```cpp
int global = 23;
decltype(global) getNumber() {
    return global;
}
```
  
### Trailing Return Type (since C++11)

- the **decl-specifier-seq** must contain the keyword **auto**
- useful when return type depends on arguments
- works both for **functions** and **function templates**

```cpp
auto f() -> int 
{
    return 23;
}

template<typename T1, typename T2>
auto g(T1 a, T2 b) -> decltype(a + b)
```

## Abbreviated function template (since C++20)

If placeholder type (**auto**/**Concept auto**) appears in **function** or **function template** parameter list, then declaration declares a **function template**, and one **invented template parameter** for each placeholder is appended to the **template parameter list**.

### Unconstrained version

```cpp
int f(auto a, auto b)

// equivalent to:
template<typename T1, typename T2>
int f(T1 a, T2 b)
```


### Constrained version

```cpp
void add(std::integral auto a, std::integral auto b);

// equivalent to:
template<std::integral T, std::integral U>
void add(T a, U b);
```