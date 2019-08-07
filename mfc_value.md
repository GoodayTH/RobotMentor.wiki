* [소스코드](https://github.com/GoodayTH/MFC_Value)

---

<img src="mfc_value_Image.png" widht="30%" height="30%">

> 세 가지 방법으로 데이터 관리
>
> CPtrList, 배열 복사, 배열 쉬프트

---

```c
// Dlg.h
// 리스트를 이용하는 방법
CPtrList m_data_list;

// 배열을 이용하는 방법 - 1
int m_data_count = 0;
int m_move_data[10];

// 배열을 이용하는 방법 - 2
int m_index = 0;
int m_index_data[10];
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

	srand((unsigned int)time(NULL));
	SetTimer(1, 500, NULL);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication1Dlg::OnPaint()
{
	CPaintDC dc(this); // 그리기를 위한 디바이스 컨텍스트입니다.

	if (IsIconic())
	{
        // ...
	}
	else
	{
		CRect r;
		CString str;
		POSITION pos = m_data_list.GetHeadPosition();

		dc.SelectStockObject(DC_BRUSH);
		dc.SetDCBrushColor(RGB(0, 0, 128));
		dc.SetBkColor(RGB(0, 0, 128));
		dc.SetTextColor(RGB(0, 255, 255));

		/*
		// 리스트를 이용하는 방법
		for(int i = 0;pos != NULL; i++) {
			str.Format(L"%d", *(int*)m_data_list.GetNext(pos));
			r.SetRect(10 + i*65, 10, 70+i*65, 40);
			dc.Rectangle(r);
			dc.DrawText(str, r, DT_CENTER | DT_VCENTER | DT_SINGLELINE);
		}
		*/

		/*
		// 배열을 이용하는 방법 - 1
		for (int i = 0; i < m_data_count; i++) {
			str.Format(L"%d", m_move_data[i]);
			r.SetRect(10 + i * 65, 10, 70 + i * 65, 40);
			dc.Rectangle(r);
			dc.DrawText(str, r, DT_CENTER | DT_VCENTER | DT_SINGLELINE);
		}
		*/

		/**/
		// 배열을 이용하는 방법 - 2
		for (int i = 0; i < m_data_count; i++) {
			str.Format(L"%d", m_index_data[(i+m_index)%10]);
			r.SetRect(10 + i * 65, 10, 70 + i * 65, 40);
			dc.Rectangle(r);
			dc.DrawText(str, r, DT_CENTER | DT_VCENTER | DT_SINGLELINE);
		}
		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication1Dlg::OnTimer(UINT_PTR nIDEvent)
{
	if (nIDEvent == 1) {
		
		int temp = rand() % 100;
		int *p = new int;
		*p = temp;
		/*
		// 리스트를 이용하는 방법
		m_data_list.AddTail(p);

		if (m_data_list.GetCount() > 10) {
			delete (int*)m_data_list.GetHead();
			m_data_list.RemoveHead();
		}
		*/

		/*
		// 배열을 이용하는 방법 - 1
		if (m_data_count < 10) {
			m_move_data[m_data_count] = temp;
			m_data_count++;
		}
		else {
			//for (int i = 0; i < 9; i++) m_move_data[i] = m_move_data[i + 1];
			memcpy(m_move_data, m_move_data + 1, sizeof(int) * 9);
			m_move_data[9] = temp;
		}
		*/

		// 배열을 이용하는 방법 - 2
		if (m_data_count < 10) {
			m_move_data[m_data_count] = temp;
			m_index_data[m_data_count] = temp;
			m_data_count++;
		}
		else {
			// m_index : 0 -> 0 ... 9
			// m_index : 1 -> 1 ... 8 9 0
			// m_index : 2 -> 2 ... 8 9 0 1
			m_index_data[m_index] = temp;
			m_index = (m_index + 1) % 10;
		}

		Invalidate(FALSE);
	}
	else {
		CDialogEx::OnTimer(nIDEvent);
	}
}
```

```c
void CMFCApplication1Dlg::OnDestroy()
{
	CDialogEx::OnDestroy();

	KillTimer(1);

	POSITION pos = m_data_list.GetHeadPosition();
	while (pos != NULL) {
		delete (int*)m_data_list.GetNext(pos);
	}
}
```