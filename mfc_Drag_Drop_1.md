* [소스코드](https://github.com/GoodayTH/MFC_Drag_Drop_1)

---

<img src="mfc_Drag_Drop_1_1.png" width="50%" height="50%">

---

> 대화상자의 Accept Files를 True로 변경

<img src="mfc_Drag_Drop_1_2.png" width="50%" height="50%">

> 대화상자에 Drag and Drop이 가능하게 된다.

> 클래스마법사의 WM_DROPFILES를 추가한다.

<img src="mfc_Drag_Drop_1_3.png" width="50%" height="50%">

```c
void CMFCApplication1Dlg::OnDropFiles(HDROP hDropInfo)
{
	m_drop_list.ResetContent();

	int count = DragQueryFile(hDropInfo, 0xFFFFFFFF/*-1*/, NULL, 0);

	wchar_t temp_path[MAX_PATH];
	for (int i = 0; i < count; i++) {
		DragQueryFile(hDropInfo, i, temp_path, MAX_PATH);
		m_drop_list.InsertString(i, temp_path);
	}

	CDialogEx::OnDropFiles(hDropInfo);
}
```