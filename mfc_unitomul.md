```c
WCHAR wcharWidechar[256] = {"abcdef"};
char charBuffer[256];

WideCharToMultiByte( CP_ACP, 0, wcharWidechar, -1, charBuffer, 256, NULL, NULL );
```

---

### 참고사이트

* [참고사이트](https://fastaping.tistory.com/33)<br>
* [참고) 멀티바이트 유니코드 차이점](https://klkl0.tistory.com/87)<br>