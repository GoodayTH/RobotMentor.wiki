* [소스코드](https://github.com/GoodayTH/MFC_Binary_View_1)

---

<img src="mfc_binary_view_1_1.png" width="50%" height="50%">

```c
// Dlg.h
CFont m_font;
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
	m_font.CreatePointFont(128, L"굴림체");
	m_bin_data_list.SetFont(&m_font);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication1Dlg::OnBnClickedSelectBtn()
{
	CFileDialog ins_dlg(TRUE);
	// TRUE : 파일열기
	// FALSE : 다른이름으로 저장

	if (IDOK == ins_dlg.DoModal()) {
		SetDlgItemText(IDC_PATH_STATIC, ins_dlg.GetPathName());
		m_bin_data_list.ResetContent();

		FILE * p_file = NULL;
		if (_wfopen_s(&p_file, ins_dlg.GetPathName(), L"rb") == 0) {
			unsigned char temp[24];
			//CString total_str, str;
			wchar_t str[128];

			int len = 24, line = 0, str_len;
			while (len == 24) {
				len = fread(temp, 1, 24, p_file);		// fread는 실제로 읽은 바이트만큼 리턴됨
				if (len > 0) {
					//total_str.Empty();
					str_len = swprintf_s(str, 128, L"%06d : ", line++);
					//total_str.Format(L"%06d : ", line++);
					for (int i = 0; i < 24; i++) {
						str_len += swprintf_s(str + str_len, 128 - str_len, L"%02X ", temp[i]);
					}
					m_bin_data_list.InsertString(-1, str);
				}
			}
			
			/*
			// CString Style
			unsigned char temp[24];
			CString total_str, str;

			int len = 24, line = 0;
			while (len == 24) {
				len = fread(temp, 1, 24, p_file);		// fread는 실제로 읽은 바이트만큼 리턴됨
				if (len > 0) {
					//total_str.Empty();
					total_str.Format(L"%06d : ", line++);
					for (int i = 0; i < 24; i++) {
						str.Format(L"%02X ", temp[i]);
						total_str += str;
					}
					m_bin_data_list.InsertString(-1, total_str);
				}
			}
			*/
			
			fclose(p_file);
		}
	}
}
```