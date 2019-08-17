* [소스코드](https://github.com/GoodayTH/MFC_Edit_Color_1)

---

<img src="mfc_EditCtrl_Color_1_5.png" width="50%" height="50%">

---

<img src="mfc_EditCtrl_Color_1_2.png" width="50%" height="50%">

> WM_CTLCOLOR 메시지를 통해서 색상을 변경할 수 있다.

```c
HBRUSH CMFCApplication1Dlg::OnCtlColor(CDC* pDC, CWnd* pWnd, UINT nCtlColor)
{
	HBRUSH hbr = CDialogEx::OnCtlColor(pDC, pWnd, nCtlColor);

	int control_id = pWnd->GetDlgCtrlID();
	if (control_id == IDC_EDIT1) {
		pDC->SetTextColor(RGB(255, 0, 0));
		pDC->SetBkColor(RGB(0, 0, 255));
	}
	
	return hbr;
}
```

<img src="mfc_EditCtrl_Color_1_3.png" width="50%" height="50%">

---

```c
// Dlg.h
HBRUSH mh_edit_bk_brush;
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

	mh_edit_bk_brush = ::CreateSolidBrush(RGB(0, 0, 128));
	SetDlgItemText(IDC_EDIT1, L"안녕하세요~");

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
HBRUSH CMFCApplication1Dlg::OnCtlColor(CDC* pDC, CWnd* pWnd, UINT nCtlColor)
{
	HBRUSH hbr = CDialogEx::OnCtlColor(pDC, pWnd, nCtlColor);

	int control_id = pWnd->GetDlgCtrlID();
	if (control_id == IDC_EDIT1) {
		pDC->SetTextColor(RGB(255, 0, 0));
		pDC->SetBkColor(RGB(0, 0, 255));
		return mh_edit_bk_brush;
	}
	
	return hbr;
}
```

```c
void CMFCApplication1Dlg::OnDestroy()
{
	CDialogEx::OnDestroy();

	DeleteObject(mh_edit_bk_brush);
}
```

<img src="mfc_EditCtrl_Color_1_4.png" width="50%" height="50%">

---

<img src="mfc_EditCtrl_Color_1_5.png" width="50%" height="50%">

```c
// Dlg.h
HBRUSH mh_edit_bk_brush;
HWND mh_old_focus = NULL;
```

```c
HBRUSH CMFCApplication1Dlg::OnCtlColor(CDC* pDC, CWnd* pWnd, UINT nCtlColor)
{
	HBRUSH hbr = CDialogEx::OnCtlColor(pDC, pWnd, nCtlColor);

	int control_id = pWnd->GetDlgCtrlID();
	//if (control_id == IDC_EDIT1) {
	if (control_id >= IDC_EDIT1 && control_id <= IDC_EDIT6) {
		pDC->SetTextColor(RGB(255, 0, 0));
		HWND cur_focus = ::GetFocus();
		if (cur_focus == pWnd->m_hWnd) {
			// 포커스가 들어오면 색상변경
			if (mh_old_focus != cur_focus) {
				if(mh_old_focus!=NULL) ::InvalidateRect(mh_old_focus, NULL, FALSE);
				mh_old_focus = cur_focus;
			}
			pDC->SetBkColor(RGB(0, 255, 0));
		}
		else
		{
			pDC->SetBkColor(RGB(0, 0, 255));
		}
		
		return mh_edit_bk_brush;
	}
	
	return hbr;
}
```

