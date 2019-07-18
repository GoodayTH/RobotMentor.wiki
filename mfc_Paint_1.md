```c
// Dlg.h
private:
    char m_is_clicked = 0;
    CPoint m_prev_point;
```

```c
// LBUTTON_DOWN
m_is_clicked = 1;
m_prev_point = point;
```

```c
// LBUTTON_UP
m_is_clicked = 0;
```

```c
// MOUSE_MOVE
if(m_is_clicked == 1) {
    CClientDC dc(this);
    dc.MoveTo(m_prev_point);        // 시작 점
    dc.LineTo(point);               // 끝 점

    m_prev_point = point;
}
else {

}
```

> 여기까지만 해도 그림이 그려진다.

![이미지](mfc_Paint_1_Image_01.png)

> 하지만 문제점이 존재
>
> 1. 내가 그리고자 하는 영역이 정해져 있어야 한다. -> 그릴 영역을 지정하자.
>
> 2. 화면이 가려지면 그 부분이 지워져 버린다. -> 그림을 기억하고 있자

---

> 내가 작업할 윈도우를 만들어 보자.

> 클래스 마법사 -> MFC 클래스 생성 -> CWnd를 상속하는 DrawWnd 생성

![이미지](mfc_Paint_1_Image_02.png)

```c
// DrawWnd.h
private:
    char m_is_clicked = 0;
    CPoint m_prev_point;
```

```c
// DrawWnd.cpp
BEGIN_MESSAGE_MAP(DrawWnd, CWnd)
    ON_WM_LBUTTONDOWN()
    ON_WM_LBUTTONUP()
    ON_WM_MOUSEMOVE()
END_MESSAGE_MAP()
```

```c
// DrawWnd::LBUTTON_DOWN
m_is_clicked = 1;
m_prev_point = point;
```

```c
// DrawWnd::LBUTTON_UP
m_is_clicked = 0;
```

```c
// DrawWnd::MOUSE_MOVE
if(m_is_clicked == 1) {
    CClientDC dc(this);
    dc.MoveTo(m_prev_point);        // 시작 점
    dc.LineTo(point);               // 끝 점

    m_prev_point = point;
}
else {

}
```

```c
// Dlg.h
#include "DrawWnd.h"

// ...

private:
    DrawWnd m_draw_wnd;
```

```c
// OnInitDialog()
m_draw_wnd.Create(NULL, NULL, WS_CHILD | WS_VISIBLE | WS_BORDER, CRect(10, 10, 300, 200), this, 25000);
```

![이미지](mfc_Paint_1_Image_03.png)

> 문제는 `CRect()`선언시 매번 매직넘버 10, 10, 300, 200을 지정해 줘야하는지??
>
> 해결책은 있다.

---

> 리소스뷰 -> 도구 상자 -> 픽처 컨트롤 추가 -> Visible 옵션을 False로 -> ID를 IDC_DRAW_RECT로 

![이미지](mfc_Paint_1_Image_04.png)

```c
// OnInitDialog()

CRect r;
// CWnd * p = GetDltItem(IDC_DRAW_RECT);
// p->GetWindowRect(r);
GetDlgItem(IDC_DRAW_RECT)->GetWindowRect(r);

m_draw_wnd.Create(NULL, NULL, WS_CHILD | WS_VISIBLE | WS_BORDER, r, this, 25000);
```

![이미지](mfc_Paint_1_Image_05.png)

> 잉??? Client영역과 Window영역의 차이로 인한 이상한 출력...

```c
// OnInitDialog()

CRect r;
// CWnd * p = GetDltItem(IDC_DRAW_RECT);
// p->GetWindowRect(r);
GetDlgItem(IDC_DRAW_RECT)->GetWindowRect(r);
ScreenToClient(r);

m_draw_wnd.Create(NULL, NULL, WS_CHILD | WS_VISIBLE | WS_BORDER, r, this, 25000);
```

![이미지](mfc_Paint_1_Image_06.png)

> 이렇게 넣으면 매번 매직넘버를 넣지 않아도 된다.

---

> 마우스 처리를 좀 더 해보자.

```c
// DrawWnd::LBUTTON_DOWN
m_is_clicked = 1;
m_prev_point = point;

SetCapture();
```

> `SetCapture();` : 내 윈도우를 벗어나도 마우스 메시지를 계속(`ReleaseCapture()`를 받기 전 까지) 받겠다.

```c
// DrawWnd::LBUTTON_UP
m_is_clicked = 0;

ReleaseCapture();
```

---

> 메모리 DC를 추가해보자.

```c
// DrawWnd.h
private:
    char m_is_clicked = 0;
    CPoint m_prev_point;
    CImage m_image;
```

> 클래스 마법사에서 WM_CREATE 추가

```c
// OnCreate
CRect r;
GetClientRect(r);

m_image.Crate(r.Width(), r.Height(), 32);

CDC * p_image_dc = CDC::FromHandle(m_image.GetDC());
p_image_dc->Rectangle(r);
m_image.ReleaseDC();
```

```c
// DrawWnd::MOUSE_MOVE
if(m_is_clicked == 1) {
    CClientDC dc(this);

    HDC h_image_dc = m_image.GetDC();
    CDC * p_image_dc = CDC::FromHandle(h_image_dc);

    p_image_dc.MoveTo(m_prev_point);        // 시작 점
    p_image_dc.LineTo(point);               // 끝 점

    m_image.ReleaseDC();

    m_image.Draw(dc, 0, 0);

    m_prev_point = point;
}
else {

}
```

```c
// OnPaint
m_image.Draw(dc, 0, 0);
```

![이미지](mfc_Paint_1_Image_07.png)