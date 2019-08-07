* [소스코드](https://github.com/GoodayTH/MFC_File_manage_2)

---

<img src="mfc_file_manage_2_Image.png" width="50%" height="50%">


```c
BOOL CMFCApplication1Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	wchar_t temp_path[MAX_PATH];
	int len = GetCurrentDirectory(MAX_PATH, temp_path);	// C:\temp 이런식으로 경로가 들어옴
	temp_path[len++] == '\\';	// C:\temp\로 경로명을 수정
	temp_path[len] == 0;		// 마지막에 NULL넣는 것도 잊지 말기

	SetDlgItemText(IDC_L_PATH_EDIT, temp_path);
	SetDlgItemText(IDC_R_PATH_EDIT, temp_path);

	DirToList(&m_left_list, temp_path);
	DirToList(&m_right_list, temp_path);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication1Dlg::DirToList(CListBox* ap_list_box, CString a_path)
{
	// 기존항목제거
	ap_list_box->ResetContent();

	CString path;
	WIN32_FIND_DATA file_data;
	a_path += L"\\";
	HANDLE h_file_list = FindFirstFile(a_path+L"*.*", &file_data);
	if (h_file_list != INVALID_HANDLE_VALUE) {
		do {
			//if (!(file_data.cFileName[0] == '.' && file_data.cFileName[1] == 0)) {// *.* 티렉토리 제외하기
				path = file_data.cFileName;
				if (file_data.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) path = L"[" + path + L"]";
				ap_list_box->InsertString(-1, path);
			//}
		} while (FindNextFile(h_file_list, &file_data));
		FindClose(h_file_list);
	}
}
```

```c
void CMFCApplication1Dlg::ChangeDir(CListBox * ap_list_box, int a_path_ctrl_id)
{
	CString str, path;
	int index = ap_list_box->GetCurSel();

	ap_list_box->GetText(index, str);
	if (str[0] == '[') {		// 디렉터리
		GetDlgItemText(a_path_ctrl_id, path);
		str.TrimLeft('[');
		str.TrimRight(']');

		if (str == L"..") {
			// ex. c:\temp\aa -> c:\temp\

			path.TrimRight('\\');
			int pos = path.ReverseFind('\\');
			path.Delete(pos + 1, path.GetLength() - pos - 1);
		}
		else {
			// ex. c:\temp\ + aa -> c:\temp\aa

			path += L"\\";
			path += str;

			// ex. c:\temp\aa -> c:\temp\aa\

			//path += L"\\";
		}
		SetDlgItemText(a_path_ctrl_id, path);
		DirToList(ap_list_box, path);
	}
}

void CMFCApplication1Dlg::OnLbnDblclkLeftList()
{
	ChangeDir(&m_left_list, IDC_L_PATH_EDIT);
}


void CMFCApplication1Dlg::OnLbnDblclkRightList()
{
	ChangeDir(&m_right_list, IDC_R_PATH_EDIT);
}
```