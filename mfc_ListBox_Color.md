> 우선 리스트 박스를 사용하기 위해서 기본 데이터를 몇개 넣어보자

```c
BOOL CMFCApplication2Dlg::OnInitDialog()
{
    // ...

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	CString str;
	for (int i = 0; i < 10; i++)
	{
		str.Format(L"itme -%d", i);
		m_data_list.InsertString(i, str);
	}
```

![이미지](mfc_ListBox_Color_Image_01.png)

> 보면 알겠지만 기본 색상은 흰색에 검은글 클릭시 파란색으로 마킹이 된다.

---

> 리소스 뷰 -> 리스트박스 속성 -> Owner Draw -> Fixed
>
> 주의할 점은 Owner Draw를 Fixed로 두게 되면 Has Strings가 False가 된다.
>
> Has String의 역할은 InsertString과 같은 ListBox의 String 함수를 쓰는지에 관한건데
>
> 사용하는 경우가 많기에 True로 둔다.

![이미지](mfc_ListBox_Color_Image_02.png)

> Owner Draw를 사용하려면 아래와 같은 작업을 해야한다.

> 클래스뷰 -> 속성 -> WM_DROWITEM 생성

![이미지](mfc_ListBox_Color_Image_03.png)

---

### List Box에 색 넣기

```c
void CMFCApplication2Dlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpDrawItemStruct)
{
    if (nIDCtl == IDC_DATA_LIST) {
		CDC * p_dc = CDC::FromHandle(lpDrawItemStruct->hDC);
		p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 0, 128));
	} else CDialogEx::OnDrawItem(nIDCtl, lpDrawItemStruct);

	CDialogEx::OnDrawItem(nIDCtl, lpDrawItemStruct);
}
```

> 꿀TIPs) `LPDRAWITEMSTRUCT`과 같이 모르는 타입을 MSDN에서 검색하고 싶다면 커서를 올리고 F1누른다. 
>
> 참고로 `LPDRAWITEMSTRUCT`은 F1(도움말)이 안되는데 LP는 데이터 타입이기에 `DRAWITEMSTRUCT`로 검색해야한다.

> 코드설명
>
> `CDC * p_dc = CDC::FromHandle(lpDrawItemStruct->hDC);` : MFC의 경우 CDC로 그려야하는데 hDC로 핸들형태로 넘어온다 이렇게 넘어온 핸들을 CDC로 변경하는 과정
>
> `p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 0, 128));` : lpDrawItemStruct->rcItem 아이템의 Rect 정보를 RGB로 색칠한다.

![이미지](mfc_ListBox_Color_Image_04.png)

---

### List Box 글자 수정하기

```c
void CMFCApplication2Dlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpDrawItemStruct)
{
	// TODO: 여기에 메시지 처리기 코드를 추가 및/또는 기본값을 호출합니다.

	if (nIDCtl == IDC_DATA_LIST) {
		CDC * p_dc = CDC::FromHandle(lpDrawItemStruct->hDC);
		p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 0, 128));

		CString str;
		m_data_list.GetText(lpDrawItemStruct->itemID, str);
		p_dc->SetTextColor(RGB(255, 255, 255));
		p_dc->TextOut(lpDrawItemStruct->rcItem.left + 5, lpDrawItemStruct->rcItem.top + 3, str);
	} else CDialogEx::OnDrawItem(nIDCtl, lpDrawItemStruct);
}
```

```c
// OnInitDialog()
m_data_list.SetItemHeight(0, 22);
// 높이를 조정하고 싶다면 위 함수를 사용
```

> 코드설명
>
> `m_data_list.GetText(lpDrawItemStruct->itemID, str);` : 현재그리는 컨트롤 ID가 불러와지고 해당 텍스트를 str에 넣는다.
>
> `p_dc->SetTextColor(RGB(255, 255, 255));` : 현재 그리려는 리스트박스 텍스르를 흰색으로 설정한다.
>
> `p_dc->TextOut(lpDrawItemStruct->rcItem.left + 5, lpDrawItemStruct->rcItem.top + 3, str);` : 현재 그리려는 텍스트의 위치를 지정한다.
>
> 여기서 현재그리려는이라는 말이 많은데 현재 그리는것은 리스트박스의 한줄한줄을 의미한다.
>
> 리스트박스는 한줄한줄 그려진다는 것에 주의!!

---

### 깜빡임을 제거해보자.

```c
void CMFCApplication2Dlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpDrawItemStruct)
{
	// TODO: 여기에 메시지 처리기 코드를 추가 및/또는 기본값을 호출합니다.

	if (nIDCtl == IDC_DATA_LIST) {
		if ((lpDrawItemStruct->itemAction & ODA_DRAWENTIRE) || (lpDrawItemStruct->itemAction & ODA_FOCUS) || (lpDrawItemStruct->itemAction & ODA_SELECT))
		{
			CDC * p_dc = CDC::FromHandle(lpDrawItemStruct->hDC);
			p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 0, 128));

			CString str;
			m_data_list.GetText(lpDrawItemStruct->itemID, str);
			p_dc->SetTextColor(RGB(255, 255, 255));
			p_dc->TextOut(lpDrawItemStruct->rcItem.left + 5, lpDrawItemStruct->rcItem.top + 3, str);
		}
	} else CDialogEx::OnDrawItem(nIDCtl, lpDrawItemStruct);
}
```

> 코드설명
>
> `if ((lpDrawItemStruct->itemAction & ODA_DRAWENTIRE) || (lpDrawItemStruct->itemAction & ODA_FOCUS) || (lpDrawItemStruct->itemAction & ODA_SELECT))` : 그려지는 상황을 정의해야한다.
>
> ODA_DRAWENTIRE : 전체 혹은 일부가 지워져서
>
> ODA_FOCUS : 포커스
>
> ODA_SELECT : 셀렉트

---

### 선택한 리스트박스 부분 색 변환

```c
void CMFCApplication2Dlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpDrawItemStruct)
{
	// TODO: 여기에 메시지 처리기 코드를 추가 및/또는 기본값을 호출합니다.

	if (nIDCtl == IDC_DATA_LIST) {
		if ((lpDrawItemStruct->itemAction & ODA_DRAWENTIRE) || (lpDrawItemStruct->itemAction & ODA_FOCUS) ODA_SELECT(lpDrawItemStruct->itemAction & ODA_SELECT))
		{
			CDC * p_dc = CDC::FromHandle(lpDrawItemStruct->hDC);
			
			if(lpDrawItemStruct->itemState & ODS_SELECTED) p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 200, 255));
			else p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 0, 128));

			CString str;
			m_data_list.GetText(lpDrawItemStruct->itemID, str);
			p_dc->SetTextColor(RGB(255, 255, 255));
			p_dc->TextOut(lpDrawItemStruct->rcItem.left + 5, lpDrawItemStruct->rcItem.top + 3, str);
		}
	} else CDialogEx::OnDrawItem(nIDCtl, lpDrawItemStruct);
}
```

> 코드설명
>
> `if(lpDrawItemStruct->itemState & ODS_SELECTED) p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 200, 255));` : 선택시 색변환

---

### 포커스 표시하기

```c
void CMFCApplication2Dlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpDrawItemStruct)
{
	// TODO: 여기에 메시지 처리기 코드를 추가 및/또는 기본값을 호출합니다.

	if (nIDCtl == IDC_DATA_LIST) {
		if ((lpDrawItemStruct->itemAction & ODA_DRAWENTIRE) || (lpDrawItemStruct->itemAction & ODA_FOCUS) ODA_SELECT(lpDrawItemStruct->itemAction & ODA_SELECT))
		{
			CDC * p_dc = CDC::FromHandle(lpDrawItemStruct->hDC);
			
			if (lpDrawItemStruct->itemState & ODS_SELECTED) {
				if (lpDrawItemStruct->itemState & ODS_FOCUS) {
					p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 200, 255));
				}
				else {
					p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 100, 255));
				}
			}
			else p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 0, 128));

			CString str;
			m_data_list.GetText(lpDrawItemStruct->itemID, str);
			p_dc->SetTextColor(RGB(255, 255, 255));
			p_dc->TextOut(lpDrawItemStruct->rcItem.left + 5, lpDrawItemStruct->rcItem.top + 3, str);
		}
	} else CDialogEx::OnDrawItem(nIDCtl, lpDrawItemStruct);
}
```

> 코드설명
>
> `if (lpDrawItemStruct->itemState & ODS_FOCUS) {` : 포커스를 받으면 색상 다시 변경

---

### 리스트 컨트롤 전체의 색상을 변경해보자.

> 클래스 뷰 -> 속성 -> WM_CTLCOLOR 활성화

![이미지](mfc_ListBox_Color_Image_05.png)

```c
// Dlg.h
CBrush m_list_bok_bk_brush;
```

```c
// Dlg.cpp
// 생성자
m_list_bok_bk_brush(RGB(0, 0, 128));
// or
m_list_bok_bk_brush.CreateSolidBrush(RGB(0, 0, 128));
```

```c
HBRUSH CMFCApplication2Dlg::OnCtlColor(CDC* pDC, CWnd* pWnd, UINT nCtlColor)
{
	HBRUSH hbr = CDialogEx::OnCtlColor(pDC, pWnd, nCtlColor);

    if(pWnd != NULL && pWnd->m_hWnd == m_data_list.m_hWnd)
    {
        hbr = m_list_box_bk_brush;
    } else hbr = CDiaogEx::OnCtlColor(pDC, pWnd, nCtlColor);
	return hbr;
}
```

> 코드설명
>
> `if(pWnd != NULL && pWnd->m_hWnd == m_data_list.m_hWnd)` : 넘어온 핸들이 리스크 박스의 핸들과 일치하는지 확인

---

### 마지막 팁 : 리스트 박스 안전하게 쓰기

```c
void CMFCApplication2Dlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpDrawItemStruct)
{
	// TODO: 여기에 메시지 처리기 코드를 추가 및/또는 기본값을 호출합니다.

	if (nIDCtl == IDC_DATA_LIST) {
        if(lpDrawItemStruct->itemID != 0xFFFFFFF && lpDrawItemStruct->itemID < m_data_list.GetCount()) {
            if ((lpDrawItemStruct->itemAction & ODA_DRAWENTIRE) || (lpDrawItemStruct->itemAction & ODA_FOCUS) ODA_SELECT(lpDrawItemStruct->itemAction & ODA_SELECT))
            {
                CDC * p_dc = CDC::FromHandle(lpDrawItemStruct->hDC);
                
                if (lpDrawItemStruct->itemState & ODS_SELECTED) {
                    if (lpDrawItemStruct->itemState & ODS_FOCUS) {
                        p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 200, 255));
                    }
                    else {
                        p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 100, 255));
                    }
                }
                else p_dc->FillSolidRect(&lpDrawItemStruct->rcItem, RGB(0, 0, 128));

                CString str;
                m_data_list.GetText(lpDrawItemStruct->itemID, str);
                p_dc->SetTextColor(RGB(255, 255, 255));
                p_dc->TextOut(lpDrawItemStruct->rcItem.left + 5, lpDrawItemStruct->rcItem.top + 3, str);
            }
        }
	} else CDialogEx::OnDrawItem(nIDCtl, lpDrawItemStruct);
}
```

> 코드설명
>
> `if(lpDrawItemStruct->itemID != 0xFFFFFFF && lpDrawItemStruct->itemID < m_data_list.GetCount()) {` : item이 정확히 들어왔는지까지 확인하는 센스!
>
> 데이터를 삭제, 삽입을 많이 할 경우 -1이 들어가는 부분이 발생하기도 한다.