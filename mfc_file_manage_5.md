* [소스코드](https://github.com/GoodayTH/MFC_File_Manage_5)

---

<img src="mfc_file_manage_5_1.png" width="50%" height="50%">

---

<img src="mfc_file_manage_5_2.png" width="50%" height="50%">

> ListBox의 Has String을 False로 변경한다.

```c
typedef struct FileItemInformation
{
	unsigned int attr;
	unsigned int h_size;
	unsigned int l_size;
	wchar_t * p_name;
	unsigned short name_len;
} FII;
```

```c
// Dlg.h
TW_FileListBox m_left_list;
TW_FileListBox m_right_list;
```

```c
void CMFCApplication1Dlg::ResetFII(CListBox* ap_list_box)
{
	int count = ap_list_box->GetCount();
	FII * p;

	for (int i = 0; i < count; i++) {
		p = (FII*)ap_list_box->GetItemDataPtr(i);
		delete p->p_name;
		delete p;
	}

	ap_list_box->ResetContent();
}
```

```c
void CMFCApplication1Dlg::DirToList(CListBox* ap_list_box, CString a_path)
{
	// 기존항목제거
	// ap_list_box->ResetContent();
	ResetFII(ap_list_box);

	WIN32_FIND_DATA file_data;
	a_path += L"\\";
	HANDLE h_file_list = FindFirstFile(a_path+L"*.*", &file_data);
	if (h_file_list != INVALID_HANDLE_VALUE) {
		int dir_index = 0, file_index = 0;
		FII *p;
		do {
			if (!(file_data.cFileName[0] == '.' && file_data.cFileName[1] == 0)) {// *.* 티렉토리 제외하기
				p = new FII;
				p->attr = file_data.dwFileAttributes;
				p->h_size = file_data.nFileSizeHigh;
				p->l_size = file_data.nFileSizeLow;
				p->name_len = (unsigned short)wcslen(file_data.cFileName);
				p->p_name = new wchar_t[p->name_len + 1];
				memcpy(p->p_name, file_data.cFileName, (p->name_len + 1) << 1 /* `*2효과` */);
				
				if (file_data.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) {
					ap_list_box->InsertString(dir_index, L"");
					ap_list_box->SetItemDataPtr(dir_index++, p);
				}
				else {
					ap_list_box->InsertString(dir_index + file_index, L"");
					ap_list_box->SetItemDataPtr(dir_index + file_index++, p);
				}

			}
		} while (FindNextFile(h_file_list, &file_data));
		FindClose(h_file_list);
	}
}
```

```c
void CMFCApplication1Dlg::ChangeDir(CListBox * ap_list_box, int a_path_ctrl_id)
{
	CString path;
	int index = ap_list_box->GetCurSel();
	FII * p = (FII*)ap_list_box->GetItemDataPtr(index);

	if (p->attr & FILE_ATTRIBUTE_DIRECTORY) {		// 디렉터리
		GetDlgItemText(a_path_ctrl_id, path);

		if (p->name_len == 2 && !memcmp(p->p_name, L"..", 4)) {		// 4bytes를 비교하는 이유는 유니코드라서 한 문자당 2바이트
			path.TrimRight('\\');
			int pos = path.ReverseFind('\\');
			path.Delete(pos + 1, path.GetLength() - pos - 1);
		}
		else {
			// ex. c:\temp\ + aa -> c:\temp\aa

			path += L"\\";
			path += p->p_name;

			// ex. c:\temp\aa -> c:\temp\aa\

			//path += L"\\";
		}
		SetDlgItemText(a_path_ctrl_id, path);
		DirToList(ap_list_box, path);
	}
}
```

```c
void CMFCApplication1Dlg::OnBnClickedLToRCopyBtn()
{
	int index = m_left_list.GetCurSel();
	if (index != LB_ERR) {
		CString src_path, dest_path;
		FII * p = (FII*)m_left_list.GetItemDataPtr(index);
		
		if(p->attr & FILE_ATTRIBUTE_DIRECTORY) {
			// 디렉터리는 복사하지 않음
			MessageBox(L"디렉토리는 복사할 수 없습니다.", L"복사 실패", MB_ICONSTOP|MB_OK);
		}
		else {
			GetDlgItemText(IDC_L_PATH_EDIT, src_path);
			GetDlgItemText(IDC_R_PATH_EDIT, dest_path);
			CopyFile(src_path +L"\\" + p->p_name, dest_path + L"\\" + p->p_name, FALSE);
			// 마지막 FALSE는 덮어쓰겠는지? FALSE일경우 덮어쓴다.
			DirToList(&m_right_list, dest_path);
		}
	}
}
```

```c
void CMFCApplication1Dlg::OnBnClickedRDleBtn()
{
	int index = m_right_list.GetCurSel();
	if (index != LB_ERR) {
		FII * p = (FII*)m_left_list.GetItemDataPtr(index);
		if(p->attr & FILE_ATTRIBUTE_DIRECTORY) {

			// 디렉터리 삭제 안함
			MessageBox(L"디렉토리는 삭제할 수 없습니다.", L"삭제 실패", MB_ICONSTOP | MB_OK);
		}
		else {
			if (IDOK == MessageBox(p->p_name, L"아래의 파일을 삭제하시겠습니까?", MB_ICONQUESTION | MB_OKCANCEL))
			{
				CString path;
				GetDlgItemText(IDC_R_PATH_EDIT, path);
				DeleteFile(path + p->p_name);
				DirToList(&m_right_list, path);
			}
		}
	}
}
```

```c
void CMFCApplication1Dlg::OnDestroy()
{
	CDialogEx::OnDestroy();

	ResetFII(&m_left_list);
	ResetFII(&m_right_list);
}
```