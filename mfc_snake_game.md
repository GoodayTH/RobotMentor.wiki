* [소스코드](https://github.com/GoodayTH/MFC_Snake_Game)

---

<img src="mfc_snake_game_Image.png" widht="50%" height="50%">

```c
// Dlg.h
CImage m_draw_image;
CDC m_draw_dc;
COLORREF m_table[60][80] = { 0, };
int m_count_map[60][80] = { 0, };
POINT m_pos = { 40, 30 };		// 녹색 뱀의 위치
int m_direction = 0;			// 0 left / 1 up / 2 right / 3 bottom
int m_eat_count = 0;
void DrawMap();
void GameOver();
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

	m_draw_image.Create(801, 601, 32);
	m_draw_dc.Attach(m_draw_image.GetDC());


	m_draw_dc.SetDCBrushColor(RGB(0, 0, 0));

	srand((unsigned int)time(NULL));
	int x, y;
	for (int i = 0; i < 300; i++) {
		x = rand() % 80;
		y = rand() % 60;
		if(m_table[y][x] == 0) m_table[y][x] = RGB(255, 0, 0);
		else i--;
	}

	//m_table[m_pos.y][m_pos.x] = RGB(0, 255, 0);
	m_count_map[m_pos.y][m_pos.x] = m_eat_count + 1;


	SetTimer(1, 200, NULL);

	DrawMap();

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication1Dlg::DrawMap()
{
	m_draw_dc.SelectStockObject(DC_BRUSH);
	m_draw_dc.SelectStockObject(DC_PEN);

	m_draw_dc.SetDCPenColor(RGB(48, 48, 12));

	for (int y = 0; y < 60; y++) {
		for (int x = 0; x < 80; x++)
		{
			if (m_count_map[y][x] > 0) {
				m_count_map[y][x]--;
				if (m_count_map[y][x] == 0) m_table[y][x] = 0;
			}
			m_draw_dc.SetDCBrushColor(m_table[y][x]);
			m_draw_dc.Rectangle(x * 10, y * 10, x * 10 + 11, y * 10 + 11);
		}
	}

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
		m_draw_image.Draw(dc, 0, 0);
		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication1Dlg::GameOver() {
	KillTimer(1);
	MessageBox(L"미션을 완료하지 못했습니다.", L"Game Over!!", MB_ICONSTOP);
}
```

```c
void CMFCApplication1Dlg::OnTimer(UINT_PTR nIDEvent)
{
	if (nIDEvent == 1) {
		//m_table[m_pos.y][m_pos.x] = 0;

		if (m_direction == 0) m_pos.x--;
		else if (m_direction == 1) m_pos.y--;
		else if (m_direction == 2) m_pos.x++;
		else m_pos.y++;

		if (m_pos.x >= 0 && m_pos.x <= 79 && m_pos.y >= 0 && m_pos.y <= 59) {
			if (m_table[m_pos.y][m_pos.x] == RGB(255, 0, 0)) {
				m_eat_count++;
				SetDlgItemInt(IDC_EAT_COUNT_EDIT, m_eat_count);
			}
			else if (m_table[m_pos.y][m_pos.x]) {
				GameOver();
				return;
			}
			m_table[m_pos.y][m_pos.x] = RGB(0, 255, 0);
			m_count_map[m_pos.y][m_pos.x] = m_eat_count + 2;
			DrawMap();
			CClientDC dc(this);
			m_draw_image.Draw(dc, 0, 0);
		}
		else {
			// 게임 오버
			GameOver();
		}
	}
	else {
		CDialogEx::OnTimer(nIDEvent);
	}
}
```

```c
BOOL CMFCApplication1Dlg::PreTranslateMessage(MSG* pMsg)
{
	if (pMsg->message == WM_KEYDOWN) {
		if (pMsg->wParam >= VK_LEFT && pMsg->wParam <= VK_DOWN) {
			int old_direction = m_direction;
			m_direction = pMsg->wParam - VK_LEFT;
			if (old_direction > m_direction) {
				if ((old_direction - m_direction) == 2) m_direction = old_direction;
			}
			else {
				if ((m_direction - old_direction) == 2) m_direction = old_direction;
			}
			return TRUE;
		}
	}
	return CDialogEx::PreTranslateMessage(pMsg);
}
```