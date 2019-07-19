> 색상을 선택할 수 있게 해보자.

> 리스트 박스를 추가하여 색상을 선택하게 해보자.
>
> 리스트 박스의 옵션은 MultiColumn : True, OwnerDraw : Fixed로 둔다.

> 리스트 박스는 이전에 구현해 둔 [THListBox](mfc_ListBox_Library)를 사용한다.

```c
// Dlg.h
#include "TH_ListBox.h"

#ifdef _DEBUG
    #pragma comment(lib, "DSH_TH_LixBox.lib");
#else
    #pragma comment(lib, "RST_TH_LixBox.lib");
#endif

class MyColorList : public TH_ListBox
{
public:
    void DrawUserItem(CDC * ap_dc, RECT * ap_rect, int a_index, void * ap_data, unsigned char a_select_flag, unsigned char a_focus_flag)
    {
        COLORREF color = GetItemData(a_index);
        CRect r(ap_rect->left + 2, ap_rect->top + 2, ap_rect->right - 2, ap_rect->botom - 2);
        ap_dc->FillSolidRect(r, color);
    }
}
```

```c
// Dlg.h
private:
    MyColorList m_color_list;
```

```c
// OnInitDialog
m_color_list.SubclassDlgItem(IDC_COLOR_LIST, this);
```

![이미지](mfc_Paint_3_Image_01.png)

---

> 색상을 선택하면 그 색상을 반영하게 변경

```c
// Dlg.h
private:
    char m_draw_type = 1;
    char m_is_clicked = 0;
    CPoint m_prev_point;
    CImage m_image, m_temp_image;

    CPen m_my_pen;
```

```c
DrawWnd::DrawWnd() : m_my_pen(PS_SOLID, 1, RGB(0, 0, 0))
{

}
```

```c
// DrawWnd::OnDestroy
m_my_pen.DeleteObject();
```

```c
// SetPenStyle(COLORREF a_color)
m_my_pen.DeleteObject();
m_my_pen.CreatePen(PS_SOLID, 1, a_color);
```

> 그림용 팬을 준비한다.

```c
// OnLbnSelchangeColorList
int index = m_color_list.GetCurSel();
if(LB_ERR != index) {
    m_draw_wnd.SetPenStype(m_color_list.GetItemData(index));
}
```

```c
// DrawWnd::MOUSE_MOVE
if(m_is_clicked == 1) {
    CClientDC dc(this);

    if(m_draw_type == PEN_MODE) {
        HDC h_image_dc = m_image.GetDC();
        CDC * p_image_dc = CDC::FromHandle(h_image_dc);

        CPen * p_old_pen = p_image_dc->SelectObject(&m_my_pen);
        p_image_dc.MoveTo(m_prev_point);        // 시작 점
        p_image_dc.LineTo(point);               // 끝 점
        p_image_dc->SelectObject(p_old_pen);

        m_prev_point = point;
        m_image.ReleaseDC();
        m_image.Draw(dc, 0, 0);
    } else if(m_draw_type == LINE_MODE) {
        CDC * p_temp_dc = CDC::FromHandle(m_temp_image.GetDC());
        m_image.Draw(*p_temp_dc, 0, 0);

        CPen * p_old_pen = p_temp_dc->SelectObject(&m_my_pen);
        p_temp_dc->MoveTo(m_prev_point);        // 시작 점
        p_temp_dc->LineTo(point);               // 끝 점
        p_temp_dc->SelectObject(p_old_pen);
        m_temp_image.ReleaseDC();
        m_temp_image.Draw(dc, 0, 0);
    } else if(m_draw_type == RECT_MODE) {
        CDC * p_temp_dc = CDC::FromHandle(m_temp_image.GetDC());

        m_image.Draw(*p_temp_dc, 0, 0);

        CPen * p_old_pen = p_temp_dc->SelectObject(&m_my_pen);
        CGdiObject *p_old_brush = p_temp_dc->SelectStockObject(NULL_BRUSH);
        p_temp_dc->Rectangle(m_prev_point.x, m_prev_point.y, point.x, point.y);
        p_temp_dc->SelectObject(p_old_brush);
        p_temp_dc->SelectObject(p_old_pen);

        m_temp_image.ReleaseDC();
        m_temp_image.Draw(dc, 0, 0);
    } else {

    }


}
else {

}
```

> `p_image_dc->SelectObject(&m_my_pen);` 을 통하여 펜을 연결한다.

```c
// OnLButtonUp
if(m_is_clicked) {
    CDC * p_image_dc = CDC::FromHandle(m_image.GetDC());
    if(m_draw_type == LINE_MODE) {
        CPen * p_old_pen = p_image_dc->SelectObject(&m_my_pen);
        p_image_dc->MoveTo(m_prev_point);
        p_image_dc->LineTo(point);
        p_image_dc->SelectObject(p_old_pen);
    } else if (m_draw_type == RECT_MODE) {
        CPen * p_old_pen = p_image_dc->SelectObject(&m_my_pen);
        CGdiObject * p_old_brush = p_image_dc->SelectStockObject(NULL_BRUSH);
        p_image_dc->Rectangle(m_prev_point.x, m_prev_point.y, point.x, point.y);
        m_image_dc->SelectObject(p_old_brush);
        p_image_dc->SelectObject(p_old_pen);
    }
    m_image.ReleaseDC();

    m_is_clicked = 0;
    ReleaseCapture();
}
```

---

> 코드를 좀 더 간단히 해보자.

```c
// Dlg.h
private:
    char m_draw_type = 1;
    char m_is_clicked = 0;
    CPoint m_prev_point;
    CImage m_image, m_temp_image;
    CPen m_my_pen;

    CDC m_image_dc, m_temp_dc;
```

> CDC를 추가한다.

```c
// OnCreate
CRect r;
GetClientRect(r);

m_image.Create(r.Width(), r.Height(), 32);
m_temp_image.Create(r.Witdh(), r.Height(), 32);

m_image_dc.Attach(m_image.GetDC());
m_image_dc.FillSolidRect(r, RGB(255, 255, 255));

m_temp_dc.Attach(m_image.GetDC());
```

```c
// OnDestroy
m_image_dc.Detach();
m_temp_dc.Detach();

m_image.ReleaseDC();
m_temp_image.ReleaseDC();
m_my_pen.DeleteObject();
```

```c
// DrawWnd::MOUSE_MOVE
if(m_is_clicked == 1) {
    CClientDC dc(this);

    if(m_draw_type == PEN_MODE) {
        CPen * p_old_pen = m_image_dc.SelectObject(&m_my_pen);
        m_image_dc.MoveTo(m_prev_point);
        m_image_dc.LineTo(point);
        m_image_dc.SelectObject(p_old_pen);

        m_prev_point = point;
        m_image.Draw(dc, 0, 0);
    } else if(m_draw_type == LINE_MODE) {
        m_image.Draw(m_temp_dc, 0, 0);

        CPen * p_old_pen = m_temp_dc.SelectObject(&m_my_pen);
        m_temp_dc.MoveTo(m_prev_point);
        m_temp_dc.LineTo(point);
        m_temp_dc.SelectObject(p_old_pen);

        m_temp_image.Draw(dc, 0, 0);
    } else if(m_draw_type == RECT_MODE) {
        m_image.Draw(m_temp_dc, 0, 0);

        CPen * p_old_pen = m_temp_dc.SelectObject(&m_my_pen);
        CGdiObject * p_old_brush = m_temp_dc.SelectStockObject(NULL_BRUSH);
        m_temp_dc.Rectangle(m_prev_point.x, m_prev_point.y, point.x, point.y);
        m_temp_dc.SelectObject(p_old_brush);
        m_temp_dc.SelectObject(p_old_pen);

        m_temp_image.Draw(dc, 0, 0);
    } else {

    }
}
else {

}
```

```c
// OnLButtonUp
if(m_is_clicked) {
    CDC * p_image_dc = CDC::FromHandle(m_image.GetDC());
    if(m_draw_type == LINE_MODE) {
        CPen * p_old_pen = m_image_dc.SelectObject(&m_my_pen);
        m_image_dc.MoveTo(m_prev_point);
        m_image_dc.LineTo(point);
        m_mage_dc.SelectObject(p_old_pen);
    } else if (m_draw_type == RECT_MODE) {
        CPen * p_old_pen = m_image_dc.SelectStockObject(NULL_BRUSH);
        m_image_dc.Rectangle(m_prev_point.x, m_prev_point.y, point.x, point.y);
        m_image_dc.SelectObject(p_old_brush);
        m_image_dc.SelectObject(p_old_pen);
    }
    m_is_clicked = 0;
    ReleaseCapture();
}
```