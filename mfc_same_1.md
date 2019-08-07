* [소스코드](https://github.com/GoodayTH/MFC_Same_Image_Selection)

---

<img src="mfc_same_1_Image.png" width="50%" height="50%">

```c
// Dlg.h
CImage m_card_image[19];		// 0 - 뒷면카드 1 ~ 18 - 각 카드
char m_table[36];
char m_view_flag = 1;
char m_first_pos = -1;		// 0 ~ 35
char m_find_count = 0;
CProgressCtrl m_time_progress;

void EndOfGame(const wchar_t * ap_ment);
void StartGame();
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
	CString str;

	for (int i = 0; i < 19; i++)
	{
		str.Format(L".\\card_image\\%03d.bmp", i);
		m_card_image[i].Load(str);
	}
	
	m_time_progress.SetRange(0, 60);
	srand((unsigned int)time(NULL));

	SetTimer(1, 3000, NULL);
	SetTimer(10, 1000, NULL);
	
	StartGame();

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication1Dlg::StartGame()
{
	SetDlgItemInt(IDC_HINT_BTN, 3);
	for (int i = 0; i < 18; i++) {
		m_table[i] = i + 1;
		m_table[18 + i] = i + 1;
	}

	// 숫자를 좀 섞어보자.
	int first, second, temp;
	for (int i = 0; i < 100; i++) {
		first = rand() % 36;
		second = rand() % 36;

		if (first != second) {
			// m_table[first] <--> m_table[second]
			temp = m_table[first];
			m_table[first] = m_table[second];
			m_table[second] = temp;
		}
	}

	m_time_progress.SetPos(60);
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
		CString str;
		int card_index;
		for (int i = 0; i < 36; i++)
		{
			if (m_table[i] == 0) continue;;		// 제거된 카드

			if (m_view_flag) card_index = m_table[i];
			else card_index = 0;
			
			m_card_image[card_index].Draw(dc, (i%6) * 36, i/6*56);

			str.Format(L"%d", m_table[i]);
			dc.TextOutW(5+ (i % 6) * 36,5+ i / 6 * 56, str);
		}

		
		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication1Dlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	if (m_view_flag != 0) return;	// 앞면을 보여주는 상태에서는 리턴

	int x = point.x / 36;
	int y = point.y / 56;

	if (x < 6 && y < 6) {
		int select_pos = y*6+x;		// 0 ~ 35
		if (m_table[select_pos] == 0) return;	// 사라진 카드를 선택

		if (m_first_pos == -1) {
			// 첫 번째 카드 선택
			m_first_pos = select_pos;
		}
		else {
			// 두 번째 카드 선택
			if (m_first_pos == select_pos) return;		// 같은 위치의 카드 선택

			if (m_table[m_first_pos] == m_table[select_pos]) {
				m_table[m_first_pos] = m_table[select_pos] = 0;
				Invalidate();

				m_find_count++;
				if (m_find_count == 18) {
					// 게임 종료(승리)
					EndOfGame(L"당신은 게임에서 승리했습니다.");
				}
			}
			else {
				m_view_flag = 2;
				SetTimer(2, 1000, NULL);
			}
			m_first_pos = -1;
		}

		CClientDC dc(this);
		int card_index = m_table[select_pos];
		m_card_image[card_index].Draw(dc, x*36, y*56);
	}

	CDialogEx::OnLButtonDown(nFlags, point);
}
```

```c
void CMFCApplication1Dlg::EndOfGame(const wchar_t * ap_ment)
{
	KillTimer(10);
	if (IDOK == MessageBox(L"다시 게임을 하시겠습니까?", ap_ment, MB_OKCANCEL | MB_ICONQUESTION))
	{
		StartGame();
		Invalidate();
	}
	else {
		// 프로그램 종료
		EndDialog(IDOK);
	}
}
```

```c
void CMFCApplication1Dlg::OnTimer(UINT_PTR nIDEvent)
{
	if (nIDEvent == 1) {
		KillTimer(1);
		m_view_flag = 0;
		Invalidate();
	}
	else if (nIDEvent == 2) {
		KillTimer(2);
		Invalidate();
	}
	else if (nIDEvent == 10) {
		int num = m_time_progress.GetPos() - 1;
		if (num > 0) {
			m_time_progress.SetPos(num);
		}
		else {
			// 게임 종료(패배)
			EndOfGame(L"당신은 게임에서 졌습니다.");
		}
	}
	else {
		CDialogEx::OnTimer(nIDEvent);
	}
}

void CMFCApplication1Dlg::OnBnClickedHintBtn()
{
	int num = GetDlgItemInt(IDC_HINT_BTN);
	if (num > 0) {
		SetDlgItemInt(IDC_HINT_BTN, num - 1);
		m_view_flag = 1;
		Invalidate();
		SetTimer(1, 3000, NULL);
	}
}
```