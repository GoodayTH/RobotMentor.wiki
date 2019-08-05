* [소스코드](https://github.com/GoodayTH/MFC_Modaless_Dlg)

---

> (참고) 새로운 대화상자를 추가할 때 Visible 속성은 항상 True로 변경!

<img src="mfc_Dlg_add_2_Image_02.png" width="70%" height="70%">

> 두 개의 대화상자를 만들고 에디트 박스를 통하여 메시지를 보내보자.

```c
// Dlg.h
public:
	afx_msg void OnBnClickedShowButton();

	NewDlg * mp_new_dlg = NULL;
	MyView * mp_my_view = NULL;
	afx_msg void OnDestroy();
protected:
	afx_msg LRESULT On27000(WPARAM wParam, LPARAM lParam);
public:
	afx_msg void OnBnClickedSetButton();
protected:
	afx_msg LRESULT On27001(WPARAM wParam, LPARAM lParam);
};
```

```c
void CMFCApplication7Dlg::OnBnClickedShowButton()
{
	if (mp_new_dlg == NULL) {
		mp_new_dlg = new NewDlg;
		mp_new_dlg->Create(IDD_NEW_DLG, this);
	}
}
```

```c
void CMFCApplication7Dlg::OnDestroy()
{
	CDialogEx::OnDestroy();

	if (mp_new_dlg != NULL) {
		On27000(0, 0);
		//mp_new_dlg->DestroyWindow();
		//delete mp_new_dlg;
	}

	mp_my_view->DestroyWindow();
	delete mp_my_view;
}
```

![이미지](mfc_Dlg_add_2_Image_01.png)

> 사용자 지정메시지 추가하기

```c
afx_msg LRESULT CMFCApplication7Dlg::On27000(WPARAM wParam, LPARAM lParam)
{
	mp_new_dlg->DestroyWindow();
	delete mp_new_dlg;
	mp_new_dlg = NULL;

	return 0;
}
```

```c
void NewDlg::OnBnClickedOk()
{
	GetParent()->PostMessageW(27000);
}
```

```c
void NewDlg::OnBnClickedSetButton()
{
	int num = GetDlgItemInt(IDC_NUM_EDIT);
	//GetParent()->SetDlgItemInt(IDC_NUM_EDIT, num);
	GetParent()->PostMessageW(27001, num);
}
```

```c
void CMFCApplication7Dlg::OnBnClickedSetButton()
{
	if (mp_new_dlg != NULL) {
		int num = GetDlgItemInt(IDC_NUM_EDIT);
		mp_new_dlg->SetDlgItemInt(IDC_NUM_EDIT, num);
	}	
}
```

```c
afx_msg LRESULT CMFCApplication7Dlg::On27001(WPARAM wParam, LPARAM lParam)
{
	// (참고) WPARAM은 UINT이기에 형변환해야함.
	int num = (int)wParam;
	if (num < 0) num = num * (-1);
	SetDlgItemInt(IDC_NUM_EDIT, num);
	return 0;
}
```

> Dlg 중 View를 추하가여 Modaless 다이얼로그를 추가할 수 있다.

![이미지](mfc_Dlg_add_2_Image_03.png)

```c
BOOL MyView::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// TODO:  여기에 추가 초기화 작업을 추가합니다.

	SetBackgroundColor(RGB(0, 100, 255));

	return TRUE;  // return TRUE unless you set the focus to a control
				  // 예외: OCX 속성 페이지는 FALSE를 반환해야 합니다.
}
```