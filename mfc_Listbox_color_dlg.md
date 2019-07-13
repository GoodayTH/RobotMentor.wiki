> 대화상자에 색상을 넣을 사격형을 먼저 그려보자.

```c
// OnPaint()
CPaintDC dc(this);

if(IsIconic())
{
    // ...
}
else
{
    dc.Rectangle(20, 20, 150, 150);
}
```

---

### 리스트박스 생성

> 기존에 생성했던 TH_ListBox.lib를 불러와서 쓸 예정

```c
# pragma

#include "TH_ListBox.h"

#ifdef _DEBUG
    #pragma commet(lib, "DTH_ListBox.lib")
#else
    #pragma comment(lib, "RTH_ListBox.lib")

class MyColorList : public TH_ListBox
{
public:
    // 원하는 함수를 오버라이딩
    void DrawUserItem(CDC *ap_dc, RECT *ap_rect, int a_index, void *ap_data, unsigend char a_select_flag, unsigned char a_focus_flag)
    {

    }
};
```

```c
// Dlg.h
private:
    MyColorList m_color_list;
```

```c
// Dlg.cpp
// OnInitDialog()
m_color_list.SubclassDlgItem(IDC_COLOR_LIST, this);

COLORREF color_table[20] = { // 넣고 싶은 색상을 추가 };

for(int i = 0; i < 20; i++)
{
    m_color_list.InsertString(i, L"");
    m_color_list.SetItemData(i, color_table[i]);
}
```

> ListBox에 색상을 추가해보자.

```c
class MyColorList : public TH_ListBox
{
public:
    // 원하는 함수를 오버라이딩
    void DrawUserItem(CDC *ap_dc, RECT *ap_rect, int a_index, void *ap_data, unsigend char a_select_flag, unsigned char a_focus_flag)
    {
        COLORREF color = GetItemData(a_index);
        ap_dc->FillSolidRect(ap_rect, color);
    }
};
```

![이미지](mfc_Listbox_color_dlg_Image_01.png)

> 색을 선택할 커서가 눈에 잘 보이지 않는다.

```c
class MyColorList : public TH_ListBox
{
public:
    // 원하는 함수를 오버라이딩
    void DrawUserItem(CDC *ap_dc, RECT *ap_rect, int a_index, void *ap_data, unsigend char a_select_flag, unsigned char a_focus_flag)
    {
        COLORREF color = GetItemData(a_index);
        CRect r(ap_rect->left + 2, ap_rect->top + 2, ap_rect->right - 2, ap_rect->bottom - 2);
        ap_dc->FillSolidRect(ap_rect, color);
    }
};
```

![이미지](mfc_Listbox_color_dlg_Image_02.png)

> 항목을 꼭 세로로 나열해야하나??

![이미지](mfc_Listbox_color_dlg_Image_03.png)

> multicolor = true로 변경

```c
// Dlg.cpp
// OnInitDialog()
m_color_list.SubclassDlgItem(IDC_COLOR_LIST, this);
m_color_list.SetColumnWidth(20);
m_color_list.SetItemHeight(0, 20);

COLORREF color_table[20] = { // 넣고 싶은 색상을 추가 };

for(int i = 0; i < 20; i++)
{
    m_color_list.InsertString(i, L"");
    m_color_list.SetItemData(i, color_table[i]);
}
```

![이미지](mfc_Listbox_color_dlg_Image_04.png)

---

### 리스트박스를 통하여 색상변경

> 우선 Select Change 메시지 추가

![이미지](mfc_Listbox_color_dlg_Image_05.png)

```c
// Dlg.h
COLORREF m_pen_color = RGB(0, 0, 0);
```

```c
// OnPaint()
CPaintDC dc(this);

if(IsIconic())
{
    // ...
}
else
{
    CPen my_pen(PS_SOLID, 5, m_penColor);
    CPen * p_old_pen = dc.SelectOBject(&my_pen);
    dc.Rectangle(20, 20, 150, 150);

    dc.SelectObject(p_old_pen);
    my_pen.DeleteObject();
}
```

```c
void CMFCApplication2Dlg::OnLbnSelchangeColorList()
{
    int index = m_color_list.GetCurSel();
    if(LB_ERR != index) {
        m_pen_color = m_color_list.GetItemData(index);
        InvalidateRect(CRect(0, 0, 200, 200));
    }
}
```

> 지금까지는 그림의 테두리만 그려지는 형태
>
> 내부까지 모두 색으로 채워보자.

---

### 그림 내부 모두 색으로 채우기

> 라디오 버튼을 통해서 하나를 선택하면 테두리
>
> 나머지 하나는 내부의 색

```c
// OnUint
CButton * p = (CButton*)GetDlgItem(IDC_RADIO_PEN);
p->SetCheck(1); // RADIO Buton Check
```

```c
// OnPaint()
CPaintDC dc(this);

if(IsIconic())
{
    // ...
}
else
{
    CPen my_pen(PS_SOLID, 5, m_penColor);
    CPen * p_old_pen = dc.SelectOBject(&my_pen);

    CBrush my_brush(m_brush_color);
    CBrush *p_old_brush = dc.SelectObject(&my_brush);
    dc.Rectangle(20, 20, 150, 150);

    dc.SelectObject(p_old_pen);
    dc.SelectObject(p_old_brush);
    my_pen.DeleteObject();
    my_brush.DeleteObject();
}
```