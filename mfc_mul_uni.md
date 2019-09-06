* [참고사이트](https://klkl0.tistory.com/87)
* [참고사이트2](https://infoinfo.tistory.com/entry/vc-%EB%A9%80%ED%8B%B0%EB%B0%94%EC%9D%B4%ED%8A%B8-%EC%9C%A0%EB%8B%88%EC%BD%94%EB%93%9C-%EB%B3%80%ED%99%98)
* [참고사이트3](http://x108zero.blogspot.com/2013/12/text-t-l.html)

---

![이미지](mfc_mul_uni_image_1.png)

> MFC에서 프로젝트를 생성하면 위와 같이 두 가지 문자 집합을 사용할 수 있다.
>
> 두 의미는 뭘까??

---

### 멀티바이트

> 아스키 코드 문자에다 다른 문자 포함
>
> 각 문자에 따라 코드 페이지가 별도로 존재(일어/한글/중어 모두 별도의 코드페이지가 있어서 단순해석하면 모두 다른 문자가 출력됨.)

> 따라서 1바이트는 영어로 처리 그 외 문자는 2바이트 처리

### 유니코드

> 새로운 코드 집합
>
> 아스키 코드 뿐만 아니라 한글, 일어 등 모든 문자를 넣음.

> 모든 문자를 2바이트로 처리

---

### 이론은 알겠고 어떻게 사용하나??

```c
// 유니코드 to 멀티바이트
// WideCharToMultiByte()

WCHAR * strWC = _T("abcde");
char strMB[1024];

WideCharToMultiByte(CP_ACP, 0, strWC, -1, strMB, 1024, NULL, NULL);
```

```c
// 멀티바이트 to 유니코드
char * strWC = "abcde"
WCHAR strWC[1024];

MultiByteToWideChar(CP_ACP, 0, strMB, -1, strWC, 1024);
```

---

### `_T` 얘는 뭔데?

```c
// Visual Studio 특성 상
// ""는 멀티바이트
// L""는 유니코드
MessageBox(NULL, "a", "b", MB_OK);      // 멀티바이트 기반
MessageBox(NULL, L"a", L"b", MB_OK);    // 유니코드 기반
```

```c
// 매번 구분해서 쓰는 것이 힘드니
_T(""); // 를 쓰게 되었다.
```