> 전체 지우기, 선 크기, 선 종류, 선 색상 채우기 기능을 추가해 보자

> 전체 지우기 기능 추가

```c
// OnBnClickClear
ClearImage();
```

```c
// ClearImage
CRect r;
GetClientRect(r);

m_image_dc.FillSolidRect(r, RGB(255, 255, 255));
Invalidate();
```

---

> 펜의 색상, 두께, 종류를 추가해보자

```c
// DrawWnd.h
COLORREF m_pen_color;
int m_pen_width, m_pen_style;

// ...

void SetPenWidth(int a_width);
void SetPenColor(COLORREF a_color);
```

```c
// DrawWnd()
m_pen_color = RGB(0, 0, 0);
m_pen_width = 1;
m_pen_style = PS_SOLID;

m_my_pen.CreatePen(m_pen_style, m_pen_width, m_pen_color);
```

```c
// ChangePen
m_my_pen.DeleteObject();
m_my_pen.CreatePen(m_pen_style, m_pen_width, m_pen_color);

m_image_dc.SelectObject(&m_my_pen);
m_temp_dc.SelectObject(&m_my_pen);
```

```c
// DrawWnd.cpp
// SetPenColor
m_pen_color = a_color;
ChangePen();
```

```c
// SetPenWidth
m_pen_width = a_width;
ChangePen();
```

```c
// SetPenStyle
m_pen_style = a_style;
ChangePen();
```

---

> 선 두께를 선택하는 리스트 박스 생성

```c
// Dlg.h
class MyWidthList : public TH_ListBox
{
public:
    void DrawUserItem(CDC * ap_dc, RECT * ap_rect, int a_index, void * ap_data, unsigned char a_select_flag, unsigned char a_focus_flag)
    {
        CString str;
        str.Format(L"%d", a_index + 1);
        ap_dc->SetTextColor(RGB(255, 200, 0));
        ap_dc->DrawText(str, ap_rect, DT_CENTER | DT_VCENTER | DT_SINGLELINE);
    }
}
```

```c
// Dlg.h
private:
    MyWidthList m_width_list;
```

```c
// OnInitDlg
// ...
m_width_list.SubclassDlgItem(IDC_WIDTH_LIST, this);
m_width_list.SetColumnWidth(25);
m_width_list.SetItemHeight(0, 25);

for(int i = 0; i < 2=10; i++) {
    m_width_list.InsertSTring(i, L"");
}
m_width_list.SetCurSel(0);
```

```c
// OnLbnSelchangeWidthList
int index = m_width_list.GetCurSel();
if(LB_ERR != index) {
    m_draw_wnd.SetPenWidth(index + 1);
}
```

![이미지](mfc_Paint_4_Image_1.png)

---

> 펜의 종류를 추가해 보자

```c
// Dlg.h
class MyStyleList : public TH_ListBox
{
private:
    CPen m_style_pen[5];

public:
    MyStyleList()
    {
        for(int i = 0; i < 5; i++) {
            m_style_pen[i].CreatePen(i, 1, RGB(255, 200, 0));
        }
    }

    virtual ~MyStyleList()
    {
        for(int i = 0; i < 5; i++) {
            m_style_pen[i].DeleteObject();
        }
    }

    void DrawUserItem(CDC * ap_dc, RECT * ap_rect, int a_index, void * ap_data, unsigned char a_select_flag, unsigned char a_focus_flag)
    {
        CPen * p_old_pen = ap_dc->SelectObject(&m_style_pen[a_index]);

        ap_dc->MoveTo(ap_rect->left + 2, ap_rect->top + (ap_rect->top + ap_rect->bottom) / 2);
        ap_dc->LineTo(ap_rect->right + 2, ap_rect->top + (ap_rect->top + ap_rect->bottom) / 2);

        ap_dc->SelectObject(p_old_pen);
    }
}
```

```c
// Dlg.h
private:
    MyStyleList m_style_list;
```

```c
// OnInitDlg
m_style_list.SubclassDlgItem(IDC_STYLE_LIST, this);
m_style_list.SetItemHeight(0, 25);

for(int i = 0; i < 5; i++) {
    m_style_list.InsertString(i, L"");
}
m_style_list.SetCurSel(0);
```

```c
// OnLbnSelectchangeStyleList
int index = m_style_list.GetCurSel();
if(LB_ERR != index) {
    m_draw_wnd.SetPenStyle(index);
}
```

![이미지](mfc_Paint_4_Image_2.png)

---

> 문제점 발생!
>
> 선이 얇을때는 상관없는데 굵어지면 선 종류가 안먹는다!

![이미지](mfc_Paint_4_Image_3.png)

```c
// ChangePen
m_my_pen.DeleteObject();

LOGBRUSH lb;
lb.lbStyle = BS_SOLID;
lb.lbColor = m_pen_color;
lb.lbHatch = 0;

m_my_pen.CreatePen(PS_GEOMETRIC | m_pen_style, m_pen_width, &lb, 0, 0);

m_image_dc.SelectObject(&m_my_pen);
m_temp_dc.SelectObject(&m_my_pen);
```

![이미지](mfc_Paint_4_Image_4.png)

---

> 도형 내부 채우기 구현

> 우선 내부에 채우기 없음 부터 구현

```c
// OnInitDialog()

// ...

COLORREF color_table[21] = { // 색상 
    , 0xFFFFFFFF}

// ...
```

```c
// Dlg.h
class MyColorList : public TH_ListBox
{
public:
    void DrawUserItem(CDC * ap_dc, RECT * ap_rect, int a_index, void * ap_data, unsigned char a_select_flag, unsigned char a_focus_flag)
    {
        COLORREF color = GetItemData(a_index);
        if(color == 0xFFFFFFFF) {
            ap_dc->SetTextColor(RGB(255, 200, 0));
            ap_dc->DrawText(L"[X]", 3, ap_rect, DT_DENTER | DT_VCENTER | DT_SINGLELNE);
        } else {
            CRect r(ap_rect->left + 2, ap_rect->top + 2, ap_rect->right - 2, ap_rect->bottom - 2);
            ap_dc->FillSolidRect(r, color);
        }
    }
}
```

![이미지](mfc_Paint_4_Image_5.png)