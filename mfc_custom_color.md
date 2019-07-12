### 사각형 네모 그려보기

```c
// OnPatin()
CPaintDC dc(this);

if (IsIconic())
{
    // ...
}
else
{
    dc.FillSolidRect(10, 10, 100, 100, RGB(0, 0, 255));
    // CDialogEx::OnPaint();
}
```

---

> 여기서 부터 사용자가 그림을 변경하게 만들겠다.

### 클릭을 통한 사각형 변경

> 클래스마법사 -> 메시지 -> WM_LButton Down

```c
void CAboutDlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	// TODO: 여기에 메시지 처리기 코드를 추가 및/또는 기본값을 호출합니다.
    CRect r(10, 10, 110, 110);
    if(r.PtInRect(point))
    {
        CColorDialog ins_dlg;
        ins_dlg.m_cc_Flags |= CC_FULLOPEN | CC_RGBINIT;
        ins_dlg.m_cc.rgbResult = m_user_color;
        if(IDOK == ins_dlg.DoModal()) {
            m_user_color = ins_dlg.GetColor();           // 색상 받기
            InvalidateRect(r);                           // 지정화면만 화면갱신
        }
    }

	CDialogEx::OnLButtonDown(nFlags, point);
}
```

```c
// Dlg.h
COLORREF m_user_color = RGB(0, 0, 255);
```

```c
// OnPatin()
CPaintDC dc(this);

if (IsIconic())
{
    // ...
}
else
{
    dc.FillSolidRect(10, 10, 100, 100, m_user_color);
    // CDialogEx::OnPaint();
}
```

> 코드설명
>
> `if(r.PtInRect(point))` : 클릭한 마우스 포인터가 Rect내에 있는지 확인
>
> `CColorDialog ins_dlg;` : 색상선택 대화상자를 출력해달라.
>
> `ins_dlg.m_cc_Flags |= CC_FULLOPEN;` : 컬러 선택 대화상자 펼친상태로
>
> `CC_RGBINIT` : 컬러 선택 대화상자의 기본색상을 지정하겠다.
>
> `ins_dlg.m_cc.rgbResult = m_user_color;` : 컬러 선택 대화상자의 기본색상으 m_user_color로 하겠다.
>
> TIPs : `ins_dlg.DoModal();` : DoModal로 실행 시 추가 생성된 대화상자가 닫히기 전에는 코드가 다음 라인으로 넘어가지 않는다.

![이미지](mfc_custom_color_Image_01.png)

---

### Button의 색생 변경하기

> Button -> 속성 -> Owner Draw -> True

![이미지](mfc_custom_color_Image_02.png)

> 클래스 마법사(Ctrl + Shift + x) -> 메시지 -> DrawItem 추가

```c
void CAboutDlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpds)
{
    if(nIDCtl == IDC_SELECTED_COLOR)
    {
        CDC *p_dc = CDC::FromHandle(lpds->hDC);
        p_dc->FillSolidRect(&lpds->rcItem, RGB(228, 228, 228));                     // 색상 채우기

        // 3d 효과 주기
        if(lpds->itemState & ODS_SELECTED) {
            p_dc->Draw3dRect(&lpds->rcItem, RGB(168, 168, 168), RGB(248, 248, 248));    
        }
        else p_dc->Draw3dRect(&lpds->rcItem, RGB(248, 248, 248), RGB(168, 168, 168));    
        
    }

	CDialogEx::OnDrawItem(nIDCtl, lpds);
}
```

> 버튼 테두리에 색상 넣기

```c
void CAboutDlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpds)
{
    if(nIDCtl == IDC_SELECTED_COLOR)
    {
        CDC *p_dc = CDC::FromHandle(lpds->hDC);
        p_dc->FillSolidRect(&lpds->rcItem, RGB(228, 228, 228));                     // 색상 채우기

        // 3d 효과 주기
        if(lpds->itemState & ODS_SELECTED) {
            p_dc->Draw3dRect(&lpds->rcItem, RGB(168, 168, 168), RGB(248, 248, 248));    
        }
        else p_dc->Draw3dRect(&lpds->rcItem, RGB(248, 248, 248), RGB(168, 168, 168));       
    }

    CRect r(lpds->rcItem.left + 3, lpds->rcItem.top + 3, lpds->rcItem.right - 3, lpds->rcItem.bottom - 3);
    p_dc->Draw3dRect(r, m_user_color);

	CDialogEx::OnDrawItem(nIDCtl, lpds);
}
```

> Invalidate을 해줘야한다.

```c
void CAboutDlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	// TODO: 여기에 메시지 처리기 코드를 추가 및/또는 기본값을 호출합니다.
    CRect r(10, 10, 110, 110);
    if(r.PtInRect(point))
    {
        CColorDialog ins_dlg;
        ins_dlg.m_cc_Flags |= CC_FULLOPEN | CC_RGBINIT;
        ins_dlg.m_cc.rgbResult = m_user_color;
        if(IDOK == ins_dlg.DoModal()) {
            m_user_color = ins_dlg.GetColor();           // 색상 받기
            GetDlgItem(IDC_SELECTED_COLOR_BTN)->Invalidate();
            InvalidateRect(r);                           // 지정화면만 화면갱신
        }
    }

	CDialogEx::OnLButtonDown(nFlags, point);
}
```

> `GetDlgItem(IDC_SELECTED_COLOR_BTN)->Invalidate();` : Invalidate Button

---

### 버튼에 글자 넣기

```c
void CAboutDlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpds)
{
    if(nIDCtl == IDC_SELECTED_COLOR)
    {
        CDC *p_dc = CDC::FromHandle(lpds->hDC);
        p_dc->FillSolidRect(&lpds->rcItem, RGB(228, 228, 228));                     // 색상 채우기

        CString str;
        GetDlgItemText(IDC_SELECTED_COLOR_BTN, str);

        // 3d 효과 주기
        if(lpds->itemState & ODS_SELECTED) {
            p_dc->Draw3dRect(&lpds->rcItem, RGB(168, 168, 168), RGB(248, 248, 248));    
        }
        else p_dc->Draw3dRect(&lpds->rcItem, RGB(248, 248, 248), RGB(168, 168, 168));       
    }

    p_dc->SetBkMode(TRANSPARENT);
    p_dc->SetTextColor(m_user_color);
    p_dc->DrawText(str, lpds->rcItem, DT_CENTER | DT_VCENTER | DT_SINGLELINE);

    CRect r(lpds->rcItem.left + 3, lpds->rcItem.top + 3, lpds->rcItem.right - 3, lpds->rcItem.bottom - 3);
    p_dc->Draw3dRect(r, m_user_color);

	CDialogEx::OnDrawItem(nIDCtl, lpds);
}
```

> 코드설명
>
> `GetDlgItemText(IDC_SELECTED_COLOR_BTN, str);` : 텍스트 받기
>
> `p_dc->DrawText(str, lpds->rcItem, DT_CENTER | DT_VCENTER | DT_SINGLELINE);` : 글자를 그리고 가운데 정렬 옵션 넣기

---

### 버튼을 클릭 시 글자/컬러 테두리를 조금 움직여 보자.

```c
void CAboutDlg::OnDrawItem(int nIDCtl, LPDRAWITEMSTRUCT lpds)
{
    if(nIDCtl == IDC_SELECTED_COLOR)
    {
        CDC *p_dc = CDC::FromHandle(lpds->hDC);
        p_dc->FillSolidRect(&lpds->rcItem, RGB(228, 228, 228));                     // 색상 채우기

        CString str;
        GetDlgItemText(IDC_SELECTED_COLOR_BTN, str);

        CRect r(lpds->rcItem);
        CRedt color_rect.SetRect(lpds->rcItem.left + 3, lpds->rcItem.top + 3, lpds->rcItem.right - 3, lpds->rcItem.bottom - 3);

        // 3d 효과 주기
        if(lpds->itemState & ODS_SELECTED) {
            r -= CPoint(1, 1);
            color_rect -= CPoint(1, 1);
            p_dc->Draw3dRect(&lpds->rcItem, RGB(168, 168, 168), RGB(248, 248, 248));    
        }
        else p_dc->Draw3dRect(&lpds->rcItem, RGB(248, 248, 248), RGB(168, 168, 168));       
    }

    p_dc->SetBkMode(TRANSPARENT);
    p_dc->SetTextColor(m_user_color);
    p_dc->DrawText(str, lpds->rcItem, DT_CENTER | DT_VCENTER | DT_SINGLELINE);

    p_dc->Draw3dRect(color_rect, m_user_color);

	CDialogEx::OnDrawItem(nIDCtl, lpds);
}
```

> 코드설명
>
> `r -= CPoint(1, 1);` : 1, 1만큼 Rect 이동