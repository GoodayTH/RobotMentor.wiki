* [소스코드](https://github.com/GoodayTH/MFC_File_manage_1)

---

<img src="mfc_file_manage_1_Image.png" widht="50%" height="50%">

> 두 가지 방법으로 디렉터리 내부 출력하기

---

```c
BOOL CMFCApplication1Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	// MFC
	m_left_list.Dir(DDL_ARCHIVE|DDL_HIDDEN|DDL_DIRECTORY, L"*.*");

	// WIN32 API
	CString path;
	WIN32_FIND_DATA file_data;
	HANDLE h_file_list = FindFirstFile(L"*.*", &file_data);
	if (h_file_list != INVALID_HANDLE_VALUE) {
		do {
			if (!(file_data.cFileName[0] == '.' && file_data.cFileName[1] == 0)) {// *.* 티렉토리 제외하기
				path = file_data.cFileName;
				if (file_data.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) path = L"[" + path + L"]";
				m_right_list.InsertString(-1, path);
			}
		} while (FindNextFile(h_file_list, &file_data));
		FindClose(h_file_list);
	}

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```