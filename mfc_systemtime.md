* [소스코드](https://github.com/GoodayTH/MFC_systemtime)

---

```c
void CMFCApplication2Dlg::OnBnClickedGetTimeBtn()
{
	/*
	// time_t, tm은 c++ 지원 함수이기에 리눅스에서도 사용이 가능!
	time_t cur_time = time(NULL);
	tm * p_time = localtime(&cur_time);

	CString str;
	str.Format(L"%d년 %d월 %d일 %d시 %d분 %d초", p_time->tm_year+1900, p_time->tm_mon+1, p_time->tm_mday, p_time->tm_hour, p_time->tm_min, p_time->tm_sec);
	*/

	/*
	// Windows 방식으로 구현
	CTime cur_time = CTime::GetCurrentTime();

	CString str;
	// str.Format(L"%d년 %d월 %d일 %d시 %d분 %d초", cur_time.GetYear(), cur_time.GetMonth(), cur_time.GetDay(), cur_time.GetHour(), cur_time.GetMinute(), cur_time.GetSecond());
	str = cur_time.Format("%A, %B, %d, %Y");
	// %A - 요일(영어로)
	// %B - 월(영어로)
	// %d - 일
	// %Y - 월(숫자로)
	// strftime 구조체의 설명을 참조하자

	str = cur_time.Format("%F %T");		// 2019-01-09 13:46:51 이런형태로 출력
	*/

	// 밀리세컨드 단위로 얻고 싶다면??
	SYSTEMTIME cur_time;
	GetLocalTime(&cur_time);

	CString str;
	str.Format(L"%d년 %d월 %d일 %d시 %d분 %d초 (%dms)", cur_time.wYear, cur_time.wMonth, cur_time.wDay, cur_time.wHour, cur_time.wMinute, cur_time.wSecond, cur_time.wMilliseconds);


	SetDlgItemText(IDC_SHOW_TIME_EDIT, str);
}
```