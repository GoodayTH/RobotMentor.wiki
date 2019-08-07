* [소스코드](https://github.com/GoodayTH/MFC_Snake_Game_ad)

---

```c
// Dlg.h
CImage m_draw_image;
CDC m_draw_dc;

// 먹이 메모리 최적화
//COLORREF m_table[60][80] = { 0, };		// 60 * 80 * 4 = 19200 Bytes(18.75K)
//POINT m_eat_pos[MAX_EAT_COUNT];			// 8 * 300 = 2400 Bytes
MapPoint m_eat_pos[MAX_EAT_COUNT];			// 2 * 300 = 600 Bytes

// 뱀 크기 메모리 최적화
//int m_count_map[60][80] = { 0, };			// 60 * 80 * 4 = 19200 Bytes(18.75K)
MapPoint m_snake_pos[MAX_LENGTH];			// 2 * 250 = 500 Bytes

// POINT m_pos = { 40, 30 };		// 녹색 뱀의 위치
MapPoint m_pos = { 40, 30 };

int m_direction = 0;			// 0 left / 1 up / 2 right / 3 bottom
int m_eat_count = 0;

int m_remain_count = MAX_EAT_COUNT;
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
	MapPoint * p = m_eat_pos, *p_check;
	for (int i = 0; i < MAX_EAT_COUNT; i++, p++) {
		p->x = rand() % 80;
		p->y = rand() % 60;

		p_check = m_eat_pos;
		for (int sub_i = 0; sub_i < i; sub_i++, p_check++) {
			if (p_check->x == p->x && p_check->y == p->y) {
				i--;
				p--;
				break;
			}
		}
	}

	DrawMap();
	SetTimer(1, 200, NULL);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication1Dlg::DrawMap()
{
	m_draw_dc.SelectStockObject(DC_BRUSH);
	m_draw_dc.SelectStockObject(DC_PEN);

	m_draw_dc.SetDCPenColor(RGB(48, 48, 12));
	m_draw_dc.SetDCBrushColor(RGB(0, 0, 0));

	// 맵 그리기
	for (int y = 0; y < 60; y++) {
		for (int x = 0; x < 80; x++)
		{
			m_draw_dc.Rectangle(x * 10, y * 10, x * 10 + 11, y * 10 + 11);
		}
	}

	// 먹이 그리기
	MapPoint * p = m_eat_pos;
	m_draw_dc.SetDCBrushColor(RGB(255, 0, 0));
	for (int i = 0; i < MAX_EAT_COUNT - m_eat_count; i++, p++)
	{
		m_draw_dc.Rectangle(p->x * 10, p->y * 10, p->x * 10 + 11, p->y * 10 + 11);
	}

	// 뱀 그리기
	p = m_snake_pos;
	m_draw_dc.SetDCBrushColor(RGB(0, 255, 0));
	for (int i = 0; i < m_eat_count + 1; i++, p++)
	{
		m_draw_dc.Rectangle(p->x * 10, p->y * 10, p->x * 10 + 11, p->y * 10 + 11);
	}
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

			MapPoint * p = m_eat_pos;
			int eat_flag = 0;

			// 먹이 체크 코드
			for (int i = 0; i < m_remain_count; i++, p++) {
				if (p->x == m_pos.x && p->y == m_pos.y) {
					m_eat_count++;
					m_remain_count--;
					SetDlgItemInt(IDC_EAT_COUNT_EDIT, m_eat_count);
					if (m_remain_count > 0 && i < m_remain_count) {
						p->x = m_eat_pos[m_remain_count].x;
						p->y = m_eat_pos[m_remain_count].y;
					}
					eat_flag = 1;	// 먹이 먹음
					break;
				}
			}

			// 먹이를 먹지 못한경우 자신과 만나는지 확인
			if (eat_flag == 0 && m_eat_count) {
				p = m_snake_pos;
				for (int i = 0; i < m_eat_count; i++, p++) {
					if (p->x == m_pos.x && p->y == m_pos.y) {
						GameOver();
					}
				}

				// 꼬리를 뒤로 이동
				p = m_snake_pos + m_eat_count;
				for (int i = 0; i < m_eat_count; i++, p++) *p = *(p - 1);
			}
			// 머리 위치 대입
			m_snake_pos[0].x = m_pos.x;
			m_snake_pos[0].y = m_pos.y;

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