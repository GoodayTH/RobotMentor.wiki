cpp_inheritance
===

```c
// Animal.h
class Animal {
public:
    Animal(int age);
private:
    int mAge;
};

// Cat.h
class Cat : public Animal {
public:
    Cat(int age, const char* name);
private:
    char* mName;
};

// Cat.cpp
Cat::Cat(int age, const char* name) : Animal(age) {
    size_t sie = strlen(name) + 1;
    strcpy(mName, name);
}
```