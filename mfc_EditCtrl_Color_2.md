* [소스코드](https://github.com/GoodayTH/MFC_Edit_Color_2)

---

<img src="mfc_EditCtrl_Color_2_1.png" width="50%" height="50%">

---

> 클래스 마법사 -> MFC 클래스 추가 -> CEdit 클래스 추가

<img src="mfc_EditCtrl_Color_2_2.png" width="50%" height="50%">

> 새로 추가한 MFC 클래스에 CTLCOLOR, KillFocus 메시지 추가

<img src="mfc_EditCtrl_Color_2_3.png" width="50%" height="50%">

```c
// TW_Edit.h
HBRUSH mh_edit_bk_brush;
```

```c
HBRUSH TW_Edit::CtlColor(CDC* pDC, UINT nCtlColor)
{
	pDC->SetTextColor(RGB(255, 0, 0));
	HWND cur_focus = ::GetFocus();
	if (cur_focus == m_hWnd) {
		pDC->SetBkColor(RGB(0, 255, 0));
	}
	else
	{
		pDC->SetBkColor(RGB(0, 0, 255));
	}


	return mh_edit_bk_brush;
}
```

```c
void TW_Edit::OnEnKillfocus()
{
	Invalidate();
}
```

```c
// Dlg.h
TW_Edit m_my_edit[6];
```

```c
BOOL CMFCApplication1Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	
	for (int i = 0; i < 6; i++) {
		SetDlgItemText(IDC_EDIT1+i, L"안녕하세요~");
		m_my_edit[i].SubclassDlgItem(IDC_EDIT1 + i, this);
	}
	
	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void TW_Edit::ChangeColor(COLORREF a_active_text_color, COLORREF a_normal_text_color, COLORREF a_bk_color)
{
	m_active_text_color = a_active_text_color;
	m_normal_text_color = a_normal_text_color;
	m_bk_color = a_bk_color;
}
```

```c
// Dlg.cpp
m_my_eidt[0].ChangeColor(RGB(0,0,0), RGB(128,0,0), RGB(0,0,128));
```