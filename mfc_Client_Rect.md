### 윈도우 작업영역(ClientRect) 윈도우 화면(WindowRect) 정의

![이미지](ClientRect_image.jpg)<br>

---

### 코드 예시 (AdjustWindowRect + SetWindowPos)

```c
# define WINSIZE_X 1920
# define WINSIZE_Y 1080

RECT rcClient = {0,0,WINSIZE_X,WINSIZE_Y};   
// 현재 윈도우의 현제 크기 - left , top , right ,bottom

// 현재 윈도우의 크기를 작업영역을 기준으로 한 크기를 얻어준다.
AdjustWindowRect(
    &rcClient,  //현제 윈도우 크기
    WINSTYLE,   //현제 윈도우 모양에 대한 스타일
    FALSE       //메뉴 있음 여부 
    );

//얻어온 사각형의 정보로 윈도우 사이즈를 셋팅한다.
SetWindowPos(
    g_hWnd,NULL,
    0,0,// 변경 위치
    (rcClient.right - rcClient.left ),  //변경 사이즈 가로
    (rcClient.bottom - rcClient.top),   //변경 사이즈 세로
    SWP_NOZORDER | SWP_NOMOVE           //옵션 플래그 F12로 타보자 // SWP - 셋 윈도우 포스
);

// SWP_NO Z ORDER -> 깊이 변경 안함
// NO MOVE - > 이동을 안한다  . 즉 변경할 위치가 바뀌지 않음.
```

---

### 윈도우 작업영역 알아내기 (GetClientRect)

```c
// 함수원형
BOOL GetClientRect(HWND hwnd, LPRECT lprc);
```

---

### 윈도우 화면 크기 알아내기 (GetSystemMetrics)

```c
// 함수원형
int GetSystemMetrics(int nIndex);
```

---

### 참고사이트

* [참고사이트](https://m.blog.naver.com/PostView.nhn?blogId=winterwolfs&logNo=10165480541&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F)<br>
* [참고사이트2](http://www.tipssoft.com/bulletin/board.php?bo_table=story&wr_id=3797&sca=&page=233)<br>
* [참고사이트3](http://blog.naver.com/PostView.nhn?blogId=challege&logNo=80049702827)<br>