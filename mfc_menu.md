* [소스코드](https://github.com/GoodayTH/MFC_menu)

---

<img src="mfc_menu_1.png" width="50%" height="50%">

---

<img src="mfc_menu_2.png" width="50%" height="50%">

> 대화상자에 내 메뉴를 추가하기

<img src="mfc_menu_3.png" width="50%" height="50%">

> 메뉴 이벤트 처리기 추가(우클릭 후 이벤트 처리기 시작)

<img src="mfc_menu_4.png" width="50%" height="50%">

> 메뉴의 ID와 Button의 ID를 동일하게 해도 똑같이 동작한다.

<img src="mfc_menu_5.png" width="50%" height="50%">

<img src="mfc_menu_6.png" width="50%" height="50%">

> 메뉴에 단축키를 부여하고 싶다면 Caption에 &를 추가하면 된다.

---

```c
void CMFCApplication1Dlg::OnBnClickedStartBtn()
{
	m_start_flag = 1;
	SetDlgItemText(IDC_STATIC_EDIT, L"시작했습니다.");
	GetDlgItem(IDC_START_BTN)->EnableWindow(FALSE);
	GetDlgItem(IDC_STOP_BTN)->EnableWindow(TRUE);
	UpdateMenu();
}


void CMFCApplication1Dlg::OnBnClickedStopBtn()
{
	m_start_flag = 0;
	SetDlgItemText(IDC_STATIC_EDIT, L"중지했습니다.");
	GetDlgItem(IDC_START_BTN)->EnableWindow(TRUE);
	GetDlgItem(IDC_STOP_BTN)->EnableWindow(FALSE);
	UpdateMenu();
}
```

```c
void CMFCApplication1Dlg::UpdateMenu()
{
	CMenu * p_menu = GetMenu();
	if (p_menu != NULL) {
		CMenu * p_sub_menu = p_menu->GetSubMenu(0);	// 첫 번째 항목의 메뉴를 얻는다.
		if (p_sub_menu != NULL) {
			p_sub_menu->EnableMenuItem(ID_START_CMD, m_start_flag*2);
			p_sub_menu->EnableMenuItem(ID_STOP_CMD, !(m_start_flag)*2);

			/*
			if (m_start_flag == 1) {
				// 시작상태
				p_sub_menu->EnableMenuItem(ID_START_CMD, MF_BYCOMMAND | MF_DISABLED);
				p_sub_menu->EnableMenuItem(ID_STOP_CMD, MF_BYCOMMAND | MF_ENABLED);
			}
			else {
				// 종료상태
				p_sub_menu->EnableMenuItem(ID_START_CMD, MF_BYCOMMAND | MF_ENABLED );
				p_sub_menu->EnableMenuItem(ID_STOP_CMD, MF_BYCOMMAND | MF_DISABLED);
			}
			*/
		}
	}
	else {

	}
}
```