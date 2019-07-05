externC
===

C / C++ 함수 호출규약이 다르기에 extern "C"를 사용하게 된다.

(참고) C++ 함수 호출규약은 namespace@function의 형태

```c
#ifdef __cplusplus
extern "C"
{
    // Function
}
#endif
```

---

## C에서 C++ 함수 호출

```c
// C++ 파일
extern "C" int test()
{
    // ...
}

// C 파일
int main()
{
    test();
}
```

---

## C++에서 C 함수 호출

```c
extern "C" int test();
```

---

[참고사이트](http://onecellboy.tistory.com/6)<br>
[참고사이트2](https://blog.naver.com/devils129/80013282472)<br>