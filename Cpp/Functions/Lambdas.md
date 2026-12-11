# Lambda Expressions

[back to index](.././INDEX.md)

## Generic programming

### Explicit Template Lambdas (since C++20)
```cpp
auto print_size = []<typename T>(const std::vector<T>& vec) {
    std::cout << "Size: " << vec.size() << '\n';
};
```
- when the template parameter cannot be deduced from arguments, call `.operator()<...>()` directly: 
```cpp
auto make_array = []<typename T, std::size_t N>() {
    return std::array<T, N>{};
};

auto arr = make_array.operator()<double, 5>();
```

- full **constraints** syntax:
```cpp
auto lambda1 = []<std::integral T>(T x) { return x * 2; };

auto lambda2 = []<typename T>(std::vector<T>& vec, T element) 
    requires std::integral<T> 
{
    vec.push_back(element);
};
```

### Generic lambda (since C++14)

```cpp
auto add = [](auto a, auto b) {
    return a + b;
};
```

- each template parameter type is deduced seperately
- requires using `decltype(...)` to get the type of parameter
- abreviated **constraints** syntax:
```cpp
auto generic = [](std::integral auto a, std::integral auto b) {
    return a + b;
};
```



## Recurrent lambdas

### Explicit Object Parameter (since C++23)

```cpp
auto factorial = [](this auto&& self, int n) -> int {
    return (n <= 1) ? 1 : n * self(n - 1);
};

int result = factorial(5);
```

### Generic lambda (since C++14)

```cpp
auto factorial = [](auto&& self, int n) -> int {
    return (n <= 1) ? 1 : n * self(self, n - 1);
};

int result = factorial(factorial, 5);
```

### Using `std::function` (since C++11)
- this introduced overhead of `std::function` 
```cpp
std::function<int(int)> factorial = [&](int n) -> int {
    return (n <= 1) ? 1 : n * factorial(n - 1);
};

int result = factorial(5); 
```

