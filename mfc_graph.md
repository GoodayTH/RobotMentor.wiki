### sin 함수 그리기

```c
// Dlg.h
private:
    CImage m_image;
    CDC m_image_dc;

    CRect m_rect;           // Client 영역저장
    CPoint m_center_pos;;   // 가운데 지점 저장

    CBrush m_red_brush;

    CPen m_grid_pen, m_sine_pen;
    int m_step = 1;
```

```c
// OnInitDialog()
m_image.Create(m_rect.Width(), m_rect.Height(), 32, 0);
m_image_dc.Attach(m_image.GetDC());

GetClientRect(m_rect);
m_center_pos = m_rect.CenterPoint();

SetBackgroundColor(RGB(0, 0, 0));
m_grid_pen.CreatePen(PS_DOT, 1, RGB(168, 168, 168));
m_sine_pen.CreatePen(PS_SOLID, 2, RGB(0, 200, 255));

m_red_brush.CreateSolidBrush(RGB(255, 0, 0));
m_image_dc.SelectObject(&m_red_brush);

SetTimer(1, 10, NULL);
```

```c
// Dlg.cpp
#include <math.h>
#define PI      3.141592
```

```c
// OnPaint
CPaintDC dc(this);

if(IsIconic()) // ...
else
{
    m_image_dc.FillSolidRect(m_rect, RGB(0, 0, 0));

    CPen *p_old_pen = m_image_dc.SelectObject(&m_grid_pen);

    // m_image_dc.SetBkMode(TRANSPARENT);              
    // 수직/수평선은 점선이고 점선 사이사이 뒷 배경색(흰색)이 나오게 됨으로 점선이 매우 밝아진다.
    // 뒷배경색을 제거하면 됨.
    // dc.SetBkColor(RGB(0, 0, 0)); 을 써도 동일하게 동작한다.

    m_image_dc.MoveTo(m_center_pos.x, 0);
    m_image_dc.LineTo(m_center_pos.x, m_rect.bottom);   // 수직선 
    m_image_dc.MoveTo(0, m_center_pos.y);
    m_image_dc.LineTo(m_rect.right, m_center_pos.y);    // 수평선

    m_image_dc.SelectObject(&m_sine_pen);

    int degree, x, y;
    double radian;

    for(x = 0; x < m_step; x++)
    {
        degree = x - m_center_pos.x;
        radian = degree * PI / 180;
        y = (int)(sin(radian) * -100) + m_center_pos.y;       // 100을 곱하는 이유는 -1~ 1은 너무 작은 값이라서 값을 키우는 일을 한다.

        if(x) {
            m_image_dc.LineTo(x, y);
        }
        else {
            m_image_dc.MoveTo(x, y);
        }
    }

    /*
    for(x = 0; x < m_rect.right; x++)
    {
        degree = x - m_center_pos.x;
        radian = degree * PI / 180;
        y = (int)(sin(radian) * -100) + m_center_pos.y;       // 100을 곱하는 이유는 -1~ 1은 너무 작은 값이라서 값을 키우는 일을 한다.

        if(x) {
            m_image_dc.LineTo(x, y);
        }
        else {
            m_image_dc.MoveTo(x, y);
        }
    }
    */
    m_image_dc.Ellipse(x - 20, y - 20, x + 20, y + 20);
    m_image_dc.SelectObject(p_old_pen);

    m_image.Draw(dc, 0, 0);
}
```

```c
// OnDestroy
m_grid_pen.DeleteObject();
m_sine_pen.DeleteObject();

m_image_dc.Detach();
m_image.ReleaseDC();

KillTimer(1);
```

```c
// OnTimer
if(nIDEvent == 1)
{
    if(m_step < m_rect_right) m_step++;
    else m_step = 1;

    Invalidate(FALSE);
}
```

---

### 마지막 이렇게 쓰는게 더 효율적

```c
// OnPaint
CPaintDC dc(this);

if(IsIconic()) // ...
else
{
    m_image.Draw(dc, 0, 0);
}
```

```c
// OnTimer
if(nIDEvent == 1)
{
    m_image_dc.FillSolidRect(m_rect, RGB(0, 0, 0));

    CPen *p_old_pen = m_image_dc.SelectObject(&m_grid_pen);

    // m_image_dc.SetBkMode(TRANSPARENT);              
    // 수직/수평선은 점선이고 점선 사이사이 뒷 배경색(흰색)이 나오게 됨으로 점선이 매우 밝아진다.
    // 뒷배경색을 제거하면 됨.
    // dc.SetBkColor(RGB(0, 0, 0)); 을 써도 동일하게 동작한다.

    m_image_dc.MoveTo(m_center_pos.x, 0);
    m_image_dc.LineTo(m_center_pos.x, m_rect.bottom);   // 수직선 
    m_image_dc.MoveTo(0, m_center_pos.y);
    m_image_dc.LineTo(m_rect.right, m_center_pos.y);    // 수평선

    m_image_dc.SelectObject(&m_sine_pen);

    int degree, x, y;
    double radian;

    for(x = 0; x < m_step; x++)
    {
        degree = x - m_center_pos.x;
        radian = degree * PI / 180;
        y = (int)(sin(radian) * -100) + m_center_pos.y;       // 100을 곱하는 이유는 -1~ 1은 너무 작은 값이라서 값을 키우는 일을 한다.

        if(x) {
            m_image_dc.LineTo(x, y);
        }
        else {
            m_image_dc.MoveTo(x, y);
        }
    }

    /*
    for(x = 0; x < m_rect.right; x++)
    {
        degree = x - m_center_pos.x;
        radian = degree * PI / 180;
        y = (int)(sin(radian) * -100) + m_center_pos.y;       // 100을 곱하는 이유는 -1~ 1은 너무 작은 값이라서 값을 키우는 일을 한다.

        if(x) {
            m_image_dc.LineTo(x, y);
        }
        else {
            m_image_dc.MoveTo(x, y);
        }
    }
    */
    m_image_dc.Ellipse(x - 20, y - 20, x + 20, y + 20);
    m_image_dc.SelectObject(p_old_pen);

    if(m_step < m_rect_right) m_step++;
    else m_step = 1;

    Invalidate(FALSE);
}
```

> 계산과 관련된 연산은 Timer에서하는게 유리
>
> OnPaint의 경우 실제 프로그램이 새로그려질환경이 되면 저 필요없는 연산을 모두 수행해야하기 때문이다.