> 클래스 마법사 -> 클래스 추가 -> MFC 클래스

![이미지](mfc_custom_widow_Image_01.png)

```c
// Dlg.h
#include "UserWnd.h"

private:
    UserWnd m_user_w;
```

```c
// Dlg.cpp
// OnInitDialog()
CRect r;
r.SetRest(50, 50, 200, 200);

m_user_w.Create(NULL, NULL, WS_VISIBLE | WS_CHILD | WS_VORDER, r, this, 25000);
```

![이미지](mfc_custom_widow_Image_02.png)

---

> 윈도우에 새로 그려보자

> 클래스 마법사 -> WM_PAINT 생성

![이미지](mfc_custom_widow_Image_03.png)

```c
// OnPaint()
CPaintDC dc(this);

CRect r;
GetClientRect(r);

dc.FillSolidRect(r, RGB(0, 0, 255));
```

![이미지](mfc_custom_widow_Image_04.png)

> 클릭이 되면 빨간색으로 변경

> 클래스 마법사 -> WM_LBUTTON_DOWN

```c
// OnLButtonDownn
{
    CRect r;
    r.SetRect(point.x - 10, point.y - 10, point + 10, point.y + 10);

    CClientDC dc(this);
    dc.FillSolidRect(r, RGB(255, 0, 0,));
}
```