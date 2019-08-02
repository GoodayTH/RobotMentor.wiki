* [소스코드](https://github.com/GoodayTH/MFC_Calender_Ctrl)

---

> Static Text는 아래와 같이 설정한다.

![이미지](mfc_calender_Image_01.png)

* Align Text : 텍스트 수평 정렬
* Center Image : 텍스트 수직 정렬
* Sunken : Static Text 살짝 들어간 효과

---

> Calender Ctrl 우클릭 -> 이벤트 처리기 마법사

![이미지](mfc_calender_Image_02.png)

> MCN_SELCAHNGE 선택 : 날짜를 변경

---

> 에디트 컨트롤의 속성은 아래와 같이 둔다.

![이미지](mfc_calender_Image_03.png)

```c
void CMFCApplication1Dlg::OnMcnSelchangeMyCalendar(NMHDR *pNMHDR, LRESULT *pResult)
{
	// LPNMSELCHANGE pSelChange = reinterpret_cast<LPNMSELCHANGE>(pNMHDR);
	SYSTEMTIME cur_time;
	m_my_calendar.GetCurSel(&cur_time);		// 달력의 현재 날짜정보를 넘긴다.

	wchar_t * p_week_str[7] = { L"일",L"월", L"화", L"수", L"목", L"금", L"토" };
	CString str;
	str.Format(L"%d년 %d월 %d일 [%s요일]", cur_time.wYear, cur_time.wMonth, cur_time.wDay, p_week_str[cur_time.wDayOfWeek]);
	// cur_time.wDayOfWeek = 요일정보
	SetDlgItemText(IDC_DATE_STATIC, str);

	str.Format(L"%04d%02d%02d.dat", cur_time.wYear, cur_time.wMonth, cur_time.wDay);

	FILE * p_file;
	if (0 == _wfopen_s(&p_file, str, L"rt,ccs=UNICODE")) {
		wchar_t temp_str[1024];
		str.Empty();

		while (fgetws(temp_str, 1024, p_file) != NULL) {
			str += temp_str;
		}
		str.Replace(L"\n", L"\r\n");
		fclose(p_file);

		SetDlgItemText(IDC_NOTE_EDIT, str);
	}
	else
	{
		SetDlgItemText(IDC_NOTE_EDIT, L"");
	}

	if(*pResult !=NULL) *pResult = 0;
}
```

```c
void CMFCApplication1Dlg::OnBnClickedSetBtn()
{
	SYSTEMTIME cur_time;
	m_my_calendar.GetCurSel(&cur_time);

	CString str;
	str.Format(L"%04d%02d%02d.dat", cur_time.wYear, cur_time.wMonth, cur_time.wDay);

	FILE * p_file;
	if (0 == _wfopen_s(&p_file, str, L"wt,ccs=UNICODE")) {
		GetDlgItemText(IDC_NOTE_EDIT, str);
		str.Replace(L"\r\n", L"\n");
		fwrite((const wchar_t*)str, (str.GetLength() + 1)*2, 1, p_file);
		fclose(p_file);
	}
}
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
	m_font.CreatePointFont(160, L"굴림");
	m_my_calendar.SetFont(&m_font);
	m_date_static.SetFont(&m_font);

	// 시작하면서 바로 날짜 나오게 하기
	OnMcnSelchangeMyCalendar(NULL, NULL);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```