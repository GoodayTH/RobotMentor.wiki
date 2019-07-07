```c
// LPSTR, LPCSTR, LPTSTR, LPCTSTR, LPWSTR, LPCWSTR
LP = Long Pointer
STR = String(char*)
C = Const
T = TCHAR, t_char(multi_byte : char / unicode : w_char 변경)
W = w_char(unicode)

LPSTR = char *
LPCSTR = const char *
LPTSTR = t_char *
LPCTSTR = const t_char *
LPWSTR = w_char *
LPCWSTR = const w_char *

//
atoi = char to int
atol = char to long
atof = char to double
itoa = int to char

// Unicode 기반
_ttoi = CString to int
_wtof = CString to double

// Multibyte 기반
atoi
atof
```

---

### 참고사이트

* [참고사이트](https://espada4897.wordpress.com/2014/12/23/lpstr%EA%B3%BC-lpctstr%EC%97%90-%EA%B4%80%ED%95%B4%EC%84%9C/)<br>
* [참고사이트2](https://sonhc.tistory.com/422)
