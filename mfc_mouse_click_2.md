* [소스코드](https://github.com/GoodayTH/MFC_Drag_Move_2)

---

![이미지](mfc_mouse_click_2_Image_01.png)

> 이번에는 이런 별 모양의 다각형을 클릭 후 드래그로 이동하게 하고 싶다.

```c
// Dlg.h
CRect m_rect;
char m_is_clicked = 0;
CPoint m_prev_pos;
CRgn m_star_rgn, m_Ellipse_rgn;
CBrush m_fill_brush;

afx_msg void OnLButtonDown(UINT nFlags, CPoint point);
afx_msg void OnLButtonUp(UINT nFlags, CPoint point);
afx_msg void OnMouseMove(UINT nFlags, CPoint point);
```

```c
BOOL CMFCApplication5Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	m_rect.SetRect(10, 10, 100, 100);

	POINT star_pos[11] = { {101, 0}, {77, 77}, {0, 77}, {62, 125},
	{39, 201}, {101, 153}, {163, 201}, {138, 125}, {201, 77}, {124, 77}, {101, 0} };

	m_star_rgn.CreatePolygonRgn(star_pos, 11, ALTERNATE);
	// ALTERNATE : 별모양 내부를 클릭해도 먹는다.

	m_fill_brush.CreateSolidBrush(RGB(0, 0, 0));
	// m_fill_brush : 별의 테두리를 그리는데 사용할 브러쉬

	m_Ellipse_rgn.CreateEllipticRgn(210, 10, 300, 100);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication5Dlg::OnPaint()
{
	CPaintDC dc(this); // 그리기를 위한 디바이스 컨텍스트입니다.

	if (IsIconic())
	{
        // ...
	}
	else
	{
		// 원 그리기
		dc.PaintRgn(&m_Ellipse_rgn);

		// 별모양 그리기
		dc.PaintRgn(&m_star_rgn);
		dc.FrameRgn(&m_star_rgn, &m_fill_brush, 1, 1);
		// FrameRgn : 도형의 테두리 색을 지정
		// (리즌지정, 브러쉬지정, 브러쉬의 사이즈 지정(x, y) 몇 필셀로 그릴지)

		// 사각형 그리기
		dc.Rectangle(m_rect);

		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication5Dlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	//if (point.x >= m_rect.left && point.y >= m_rect.top && 
	//	point.x <= m_rect.right && point.y <= m_rect.bottom)
	if(m_rect.PtInRect(point))
	{
		m_is_clicked = 1;		// 사각형
	}
	else if (m_star_rgn.PtInRegion(point)) {
		m_is_clicked = 2;		// 별
	}
	else if (m_Ellipse_rgn.PtInRegion(point)) {
		m_is_clicked = 3;		// 원
	}

	if (m_is_clicked)
	{
		m_prev_pos = point;
		SetCapture();
	}

	CDialogEx::OnLButtonDown(nFlags, point);
}

```

```c
void CMFCApplication5Dlg::OnLButtonUp(UINT nFlags, CPoint point)
{
	if (m_is_clicked) {
		m_is_clicked = 0;
		ReleaseCapture();
	}

	CDialogEx::OnLButtonUp(nFlags, point);
}
```

```c
void CMFCApplication5Dlg::OnMouseMove(UINT nFlags, CPoint point)
{
	if (m_is_clicked) {
		CPoint move_pos;
		move_pos = point - m_prev_pos;
		if (m_is_clicked == 1) {
			m_rect = m_rect + move_pos;
			/*
			m_rect.left += move_pos.x;
			m_rect.top += move_pos.y;
			m_rect.right += move_pos.x;
			m_rect.bottom += move_pos.y;
			*/
		}
		else if (m_is_clicked == 2) {
			// 안됨 -> m_star_rgn = m_star_rgn + move_pos;
			m_star_rgn.OffsetRgn(move_pos);
		}
		else if (m_is_clicked == 3) {
			m_Ellipse_rgn.OffsetRgn(move_pos);
		}

		m_prev_pos = point;
		Invalidate();
	}

	CDialogEx::OnMouseMove(nFlags, point);
}
```