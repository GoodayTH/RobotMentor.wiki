* [소스코드](https://github.com/GoodayTH/MFC_popup_1)

---

<img src="mfc_popup_1_1.png" width="50%" height="50%">

---

<img src="mfc_popup_1_2.png" width="50%" height="50%">

> 메뉴의 명령추가는 클래스 마법사에서 한다.

---

```c
void CMFCApplication1Dlg::OnRButtonDown(UINT nFlags, CPoint point)
{
	CMenu menu;
	menu.LoadMenu(IDR_MY_MENU);
	CMenu * p_sub_menu = menu.GetSubMenu(0);

	CPoint pos;
	GetCursorPos(&pos);

	p_sub_menu->TrackPopupMenu(TPM_LEFTALIGN, pos.x, pos.y, this);
	menu.DestroyMenu();

	CDialogEx::OnRButtonDown(nFlags, point);
}
```

```c
void CMFCApplication1Dlg::OnMyOpen()
{
	AfxMessageBox(L"열기가 선택");
}


void CMFCApplication1Dlg::OnMyClose()
{
	AfxMessageBox(L"닫기가 선택");
}
```