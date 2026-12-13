# Templates
[back to index](./INDEX.md)

## Member Template

Inside normal class:
```cpp
class Logger {
public:
    template <typename T>
    void log(const T& item) { // Member function template
        std::cout << item << '\n';
    }
};

Logger logger;         // No <T> needed to create the object
logger.log(42);        // Instantiates log<int>
logger.log("Hello");   // Instantiates log<const char[6]>
```

Inside **class template** (generated class is called **template class**):
```cpp
template <typename T>
class Container {
public:
    template <typename U>
    void convertAndStore(const U& input);
};

// outside the class definition requires both template parameter lists
template <typename T>
template <typename U>
void Container<T>::convertAndStore(const U& input) {
    // ...
}
```

### Member Template
- can be a member of both **non-template class** or a **class template** 
- member function template cannot be virtual

```cpp
struct Container {
    // 1. Nested struct/class template
    template <typename T>
    struct NestedNode {
        T data;
        void show() const { std::cout << "Node: " << data << '\n'; }
    };

    // 2. Member alias template (C++11)
    template <typename T>
    using Vec = std::vector<T>;

    // 3. Static member variable template (C++14)
    // Note: Non-static data members cannot be templates
    template <typename T>
    static constexpr T default_val = T{};

    // 4a. Member constructor template
    template <typename T>
    Container(T init_msg) {
        std::cout << "Constructed with: " << init_msg << '\n';
    }

    // 4b. Regular member function template
    template <typename U>
    void print(const U& item) const {
        std::cout << "Item: " << item << '\n';
    }

    // 4c. Conversion operator template
    template <typename T>
    operator T() const {
        return default_val<T>;
    }
};
```