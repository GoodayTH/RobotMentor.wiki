### ListBox의 OwerDraw 클래스화 하기

> OwnerDraw를 좀 더 간단하게 써보자.

> 프로젝트 -> 클래스 마법사 (Ctrl+Shift+x) -> 클래스 추가 -> MFC 클래스 추가

![이미지](mfc_ListBox_Libarary_Image_01.png)

> 기본 클래스를 CListBox로 설정 후 생성

![이미지](mfc_ListBox_Libarary_Image_02.png)

> 아래와 같이 생성 됨.

```c
#pragma once

// TH_ListBox

class TH_ListBox : public CListBox
{
	DECLARE_DYNAMIC(TH_ListBox)

public:
	TH_ListBox();
	virtual ~TH_ListBox();

protected:
	DECLARE_MESSAGE_MAP()
};
```

> 다시 클래스 마법사 실행 (프로젝트 -> 클래스 마법사(Ctrl+Shit+x))
>
> 클래스 이름을 TH_ListBox로 변경

![이미지](mfc_ListBox_Libarary_Image_03.png)

> CTLCOLOR, DrawItem 메시지 추가

![이미지](mfc_ListBox_Libarary_Image_04.png)

```c
HBRUSH TH_ListBox::CtlColor(CDC* /*pDC*/, UINT /*nCtlColor*/)
{
	// TODO:  여기서 DC의 특성을 변경합니다.

	// TODO:  부모 처리기가 호출되지 않을 경우 Null이 아닌 브러시를 반환합니다.
	return NULL;
}

void TH_ListBox::DrawItem(LPDRAWITEMSTRUCT /*lpDrawItemStruct*/)
{
	// TODO: 여기에 메시지 처리기 코드를 추가합니다.
}
```

> 코드를 작성해보자.

```c
void TH_ListBox::DrawItem(LPDRAWITEMSTRUCT lpds)
{
	if (lpds->iTemID != 0xFFFFFFFF && lpds->itemID < GetCount()) {
		if ((lpds->itemAction & ODA_DRAWENTIRE) || (lpds->itemAction & ODA_FOCUS) ODA_SELECT(lpds->itemAction & ODA_SELECT))
		{
			CDC * p_dc = CDC::FromHandle(lpds->hDC);
			
			if (lpds->itemState & ODS_SELECTED) {
				if (lpds->itemState & ODS_FOCUS) p_dc->FillSolidRect(&lpds->rcItem, RGB(0, 200, 255));
                else p_dc->FillSolidRect(&lpds->rcItem, RGB(0, 100, 200)); 

                    p_dc->SetTextColor(RGB(255, 255, 0));
				}
			}
			else {
                p_dc->FillSolidRect(&lpds->rcItem, RGB(0, 0, 128));
                p_dc->SetTextColor(RGB(128, 128, 0));
            }

			CString str;
			GetText(lpds->itemID, str);
			p_dc->TextOut(lpds->rcItem.left + 5, lpds->rcItem.top + 6, str);
		}
}
```

> 코드설명
>
> `void TH_ListBox::DrawItem(LPDRAWITEMSTRUCT lpds)` : LPDRAWITEMSTRUCT가 주석처리되어 있는데 사용을 위해서 주석을 푼다.
>
> `if (lpds->iTemID != 0xFFFFFFFF && lpds->itemID < GetCount()) {` : lpds에서 itemID를 확인, GetCount함수는 현재 클래스가 ListBox이기에 그냥 사용이 가능하다.
>
> `GetText(lpDrawItemStruct->itemID, str);` : GetText역시 해당 클래스가 ListBox클래스이기에 그냥 쓰면된다.

```c
// TH_ListBox.h
private:
	CBrush m_list_box_bk_brush;
```

```c
// TH_ListBox.cpp
TH_ListBox::TH_ListBox() : m_list_box_bk_brush(RGB(0, 0, 128))
{
}
```

```c
HBRUSH TH_ListBox::CtlColor(CDC* /*pDC*/, UINT /*nCtlColor*/)
{
	return m_list_box_bk_brush;
}
```

> 코드설명
>
> `return m_list_box_bk_brush;` : 

---

### 사용하기

```c
// Dlg.h
#include "TH_ListBox.h"

// ...

TH_ListBox m_data_list;     // CListBox m_data_list;

// OwnerDraw, CtlColor 함수는 Dlg에서 삭제한다.
```

```c
// OnInitDialog()
m_data_list.SubclassDlgItem(IDC_DATA_LIST, this);
```

> 다이얼로그의 ListBox를 연결한다

> 단순히 h / cpp파일을 옮겨서 나만의 ListBox를 사용할 수 있다.

---

### 라이브러리화 해보자.

> 새 프로젝트 만들기 -> Visual C++ -> Windows 데스크톱 -> Windows 데스크톱 마법사

![이미지](mfc_ListBox_Libarary_Image_05.png)

> 정적 라이브러리 + MFC 선택

![이미지](mfc_ListBox_Libarary_Image_06.png)

> 위에서 작성했던 TH_ListBox.h/cpp를 붙여넣기 한다.
>
> 빌드를 해본다. -> lib 파일이 생성된다.

---

### lib를 사용해본다.

> 우선 기존 Dlg에서 TH_ListBox.cpp파일을 삭제한다.
>
> 다음과 같이 lib를 사용한다.

```c
// Dlg.cpp
#pragma comment(lib, "TH_ListBox.lib")
```

> 헤더파일과 lib만으로 동일하게 사용이 가능하다.

---

### 라이브러리 인터페이스 추가 (ListBox 색상 변경 기능)

```c
// TH_ListBox.h
COLORREF m_select_color, m_focus_color, m_bk_color;

// ...

void SetItemColor(COLORREF a_select_color, COLORREF a_focus_color, COLORREF a_bk_color);
```

```c
// TH_ListBox.cpp
TH_ListBox::TH_ListBox()
{
    m_select_color = RGB(0, 100, 200);
    m_focus_color = RGB(0, 200, 255);
    m_bk_color = RGB(0, 0, 128);
}

void TH_ListBox::SetItemColor(COLORREF a_select_color, COLORREF a_focus_color, COLORREF a_bk_color)
{
    m_select_color = a_select_color;
    m_focus_color = a_focus_color;
    m_bk_color = a_bk_color;

    m_list_box_bk_brush.DeleteObject();
    m_list_box_bk_brush.CreateSolidBrush(m_bk_color);
}
```

> 대략 아래와 같은 식으로...

```c
// DrawItem함수에 색상을 반영
void TH_ListBox::DrawItem(LPDRAWITEMSTRUCT lpds)
{
	if (lpds->iTemID != 0xFFFFFFFF && lpds->itemID < GetCount()) {
		if ((lpds->itemAction & ODA_DRAWENTIRE) || (lpds->itemAction & ODA_FOCUS) ODA_SELECT(lpds->itemAction & ODA_SELECT))
		{
			CDC * p_dc = CDC::FromHandle(lpds->hDC);
			
			if (lpds->itemState & ODS_SELECTED) {
				if (lpds->itemState & ODS_FOCUS) p_dc->FillSolidRect(&lpds->rcItem, a_select_color);
                else p_dc->FillSolidRect(&lpds->rcItem, a_focus_color); 

                    p_dc->SetTextColor(RGB(255, 255, 0));
				}
			}
			else {
                p_dc->FillSolidRect(&lpds->rcItem, a_bk_color);
                p_dc->SetTextColor(RGB(128, 128, 0));
            }

			CString str;
			GetText(lpds->itemID, str);
			p_dc->TextOut(lpds->rcItem.left + 5, lpds->rcItem.top + 6, str);
		}
}
```

---

### 라이브러리 인터페이스 추가 (오버라딩 가능하게 만들기)

```c
// TH_ListBox.h
virtual void DrawListItem(CDC *ap_dc, RECT *ap_rect, int a_index, void *ap_data, unsigned char a_select_flag, unsigned char a_focus_flag);
virtual void DrawUserItem(CDC *ap_dc, RECT *ap_rect, int a_index, void *ap_data, unsigned char a_select_flag, unsigned char a_focus_flag);
```

```c
// TH_ListBox.cpp
void TH_ListBox::DrawUserItem(CDC *ap_dc, RECT *ap_rect, int a_index, void *ap_data, unsigned char a_select_flag, unsigned char a_focus_flag)
{
    if (a_select_flag) ap_dc->SetTextColor(RGB(255, 255, 0));
    else ap_dc->SetTextColor(RGB(128, 128, 0)); 

    CString str;
    GetText(a_index, str);
    p_dc->TextOut(ap_rect->left + 5, ap_rect->top + 6, str);
}

void TH_ListBox::DrawListItem(CDC *ap_dc, RECT *ap_rect, int a_index, void *ap_data, unsigned char a_select_flag, unsigned char a_focus_flag)
{
    if(a_select_flag) {
        if(a_focus_flag) ap_dc->FillSolidRect(ap_rect, m_focus_color);
        else ap_dc->FillSolidRect(ap_rect, m_select_color);
    }
    else {
        ap_dc->FillSolidRect(ap_rect, m_bk_color);
    }
    DrawUserItem(ap_dc, ap_rect, a_index, ap_data, a_select_flag, a_focus_flag);
}
```

```c
void TH_ListBox::DrawItem(LPDRAWITEMSTRUCT lpds)
{
	if (lpds->iTemID != 0xFFFFFFFF && lpds->itemID < GetCount()) {
		if ((lpds->itemAction & ODA_DRAWENTIRE) || (lpds->itemAction & ODA_FOCUS) ODA_SELECT(lpds->itemAction & ODA_SELECT))
		{
			CDC * p_dc = CDC::FromHandle(lpds->hDC);
			DrawListItem(p_dc, &lpds->rcItem, lpds->itemID, (void*)lpds->itemData, lpds->itemState & ODS_SELECTED, lpds->itemState & ODS_FOCUS);
```

> 상속받아서 오버라이딩해보자.

```c
// Dlg.h
class MyListBox : public TH_ListBox
{
public:
    virtual void DrawListItem(CDC *ap_dc, RECT *ap_rect, int a_index, void *ap_data, unsigned char a_select_flag, unsigned char a_focus_flag);
}
```

---

### 꿀 팁~

> 라이브러리 헤더에 오버라이딩 함수 예제 코드를 추가해준다.

```c
// TH_ListBox.h

// #pragma comment (lib, "TW_ListBox.lib")
/*
void TH_ListBox::DrawUserItem(CDC *ap_dc, RECT *ap_rect, int a_index, void *ap_data, unsigned char a_select_flag, unsigned char a_focus_flag)
{
    if (a_select_flag) ap_dc->SetTextColor(RGB(255, 255, 0));
    else ap_dc->SetTextColor(RGB(128, 128, 0)); 

    CString str;
    GetText(a_index, str);
    p_dc->TextOut(ap_rect->left + 5, ap_rect->top + 6, str);
}
*/
```