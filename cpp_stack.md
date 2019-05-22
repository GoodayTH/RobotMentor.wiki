* 후입 선출(LIFO) 자료구조

![이미지](cpp_stack_image_01.png)

---

```c
#include <stack>

int main() {
    std::stack<std::string> studentNameStack;
    studentNameStack.push("CoCo");
    studentNameStack.push("Mocha");

    while(!studentNameStack.empty())
    {
        std::cout << studentNameStack.top() << std::endl;
        studentNameStack.pop();
    }

    return 0;
}
```