* [소스코드](https://github.com/GoodayTH/MFC_popup_2)

---

<img src="mfc_popup_2_1.png" width="50%" height="50%">

---

```c
void CMFCApplication1Dlg::OnRButtonUp(UINT nFlags, CPoint point)
{
	CMenu menu;
	menu.CreatePopupMenu();
	CString str;
	for (int i = 0; i < 5; i++) {
		str.Format(L"%d번 메뉴", i);
		menu.AppendMenu(MF_STRING, 20000 + i, str);	// WM_COMMAND가 발새하고 wParam에서 메시지번호를 확인해야함.
	}
	
	CPoint pos;
	GetCursorPos(&pos);
	menu.TrackPopupMenu(TPM_LEFTALIGN, pos.x, pos.y, this);
	menu.DestroyMenu();

	CDialogEx::OnRButtonUp(nFlags, point);
}
```

```c
BOOL CMFCApplication1Dlg::OnCommand(WPARAM wParam, LPARAM lParam)
{
	int cmd_id = LOWORD(wParam);

	if (cmd_id > 20000 && cmd_id < 20005) {
		CString str;
		str.Format(L"%d 항목을 선택했습니다.", cmd_id - 20000);
		AfxMessageBox(str);
	}

	return CDialogEx::OnCommand(wParam, lParam);
}
```

```c
void CMFCApplication1Dlg::OnMyCommand()
{
	// 20000 메시지 처리
	AfxMessageBox(L"첫 번째 항목을 선택");
}
```