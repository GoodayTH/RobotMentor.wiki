* [소스코드](https://github.com/GoodayTH/MFC_Pattern_Brush)

---

```c
// Dlg.h
CBrush m_my_brush;
CBrush m_num_brush;
```

```c
void CMFCApplication1Dlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	CClientDC dc(this);

	CBrush * p_old_brush = dc.SelectObject(&m_my_brush);
	dc.SetBrushOrg(point.x - 24, point.y - 24);
	// dc.Rectangle(point.x-24, point.y-24, point.x+24, point.y+24);
	dc.Ellipse(point.x - 24, point.y - 24, point.x + 24, point.y + 24);
	dc.SelectObject(p_old_brush);

	CDialogEx::OnLButtonDown(nFlags, point);
}
```

```c
void CMFCApplication1Dlg::OnMouseMove(UINT nFlags, CPoint point)
{
	/*
	if (nFlags & MK_LBUTTON) {
		if (point.x < 160 && point.y < 48) {
			CClientDC dc(this);

			CBrush * p_old_brush = dc.SelectObject(&m_num_brush);
			CGdiObject * p_old_pen = dc.SelectStockObject(NULL_PEN);
			dc.Rectangle(point.x - 5, point.y - 5, point.x + 5, point.y + 5);
			dc.SelectObject(p_old_brush);
			dc.SelectObject(p_old_pen);
		}
	}
	*/

	CDialogEx::OnMouseMove(nFlags, point);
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
		// CBrush * p_old_brush = dc.SelectObject(&m_my_brush);
		// dc.Rectangle(0, 0, 200, 200);
		dc.FillSolidRect(0, 0, 160, 48, RGB(218, 218, 218));
		// dc.SelectObject(p_old_brush);
		// CDialogEx::OnPaint();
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

	CBitmap my_bmp, num_bmp;
	my_bmp.LoadBitmapW(IDB_TH_IMAGE);
	num_bmp.LoadBitmapW(IDB_NUM_IMAGE);

	m_my_brush.CreatePatternBrush(&my_bmp);
	m_num_brush.CreatePatternBrush(&num_bmp);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```