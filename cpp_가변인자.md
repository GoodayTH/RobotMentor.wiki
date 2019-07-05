cpp_variadic
===

> 사실 그리 중요하지 않음 ...

> 가변 인자? 가변 매개변수와 같은 말인데 매개변수의 개수를 가변적으로 조정가능
>
> 예를 들어 보자

```c
int main() {
    const char* champion = "Lulu";

    printf("My most champion is %s", champion);
    // 매개변수(인자)가 2개

    printf("%d, %d, %s", 10, 20, champion);
    // 흐잉?? 몇개 까지 늘어나는겨??
}
```

---

### 요렇게 쓴다!

```c
template<typename ... Arguments>
class <클래스명>
{
};
```