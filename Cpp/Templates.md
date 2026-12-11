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
