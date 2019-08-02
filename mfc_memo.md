* [소스코드](https://github.com/GoodayTH/MFC_Memo)

---

> 기본적으로 editctrl의 속성설정은 알래와 같이한다.

![이미지](mfc_memo_image_01.png)

* Multiline : 여러줄 입력을 받겠다.
* No Hide Selection : 드래그 후 포커스를 잃어도 드래그한 지점을 보여주겠다.
* Want Return : 라인을 넘길때 Ctrl+Enter가 아니라 Enter로 넘기겠다.

---

> 참고, 기본적으로 Visual Studio 기본 파일 cpp, h 등 은 UTF-8로 인코딩 되어 있다.

![이미지](mfc_memo_image_02.png)

> 따라서 코딩 시 자신의 프로젝트에서 사용하는 아스키코드, 유니코드 등의 인코딩방식으로 변경을 해 줘야한다.

---

```c
void CMFCApplication2Dlg::OnBnClickedOpenBtn()
{
	wchar_t name_file[] = L"모든 파일(*.*)|*.*|C++ 파일(*.cpp)|*.cpp|Header 파일(*.h)|*.h|텍스트 파일(*.txt)|*.txt||";
	CFileDialog ins_dlg(TRUE, L"cpp", L"*.cpp", OFN_HIDEREADONLY | OFN_NOCHANGEDIR, name_file, NULL);
	// 1 - TRUE : 파일 열기 대화상자 / FALSE : 파일 저장 대화상자
	// cpp : 파일 이름을 기본지정
	// OFN_NOCHANGEDIR - 워킹 디렉터리 정보를 변환하지 않는다.
	// NULL - 부모 윈도우 넣는자리
	ins_dlg.m_ofn.nFilterIndex = 2;
	// 디폴트 파일 필터의 선택이 필터의 두 번째 인자 C++ 파일(*.cpp)로 지정
	if (IDOK == ins_dlg.DoModal()) {
		SetDlgItemText(IDC_PATH_EDIT, ins_dlg.GetPathName());
		// 전체 경로를 출력

		FILE * p_file = NULL;
		CString str;
		if (0 == _wfopen_s(&p_file, ins_dlg.GetPathName(), L"rt")) {
			char temp_str[1024];
			int length;
			wchar_t unicode_str[1024];

			while (fgets(temp_str, 1024, p_file) != NULL) {	// 한 줄 씩 읽어나간다. 
				// UTF to 유니코드
				length = MultiByteToWideChar(CP_UTF8, 0, temp_str, -1, NULL, 0);
				MultiByteToWideChar(CP_UTF8, 0, temp_str, -1, unicode_str, length);

				str += unicode_str;
			}
			str.Replace(L"\n", L"\r\n");	// 개행문자 수정
			SetDlgItemText(IDC_NOTE_EDIT, str);
			fclose(p_file);
		}
	}
}
```

```c
void CMFCApplication2Dlg::OnBnClickedSaveBtn()
{
	wchar_t name_file[] = L"모든 파일(*.*)|*.*|C++ 파일(*.cpp)|*.cpp|Header 파일(*.h)|*.h|텍스트 파일(*.txt)|*.txt||";
	CFileDialog ins_dlg(FALSE, L"cpp", L"*.cpp", OFN_HIDEREADONLY | OFN_NOCHANGEDIR | OFN_OVERWRITEPROMPT, name_file, NULL);
	ins_dlg.m_ofn.nFilterIndex = 2;
	//OFN_OVERWRITEPROMPT : 저장 시 해당 파일이 존재하면 저장할지 다시 묻기
	
	if (IDOK == ins_dlg.DoModal()) {
		SetDlgItemText(IDC_PATH_EDIT, ins_dlg.GetPathName());

		FILE * p_file = NULL;
		CString str;
		if (0 == _wfopen_s(&p_file, ins_dlg.GetPathName(), L"wt")) {
			GetDlgItemText(IDC_NODE_EDIT, str);
			str.Replace(L"\r\n", L"\n");

			int length = WideCharToMultiByte(CP_ACP, 0, str, -1, NULL, 0, NULL, NULL);
			char * p = new char[length];
			WideCharToMultiByte(CP_ACP, 0, str, -1, p, length, NULL, NULL);
			fwrite(p, length, 1, p_file);

			delete[] p;
			fclose(p_file);
		}
	}
}
```