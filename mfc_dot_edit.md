* [소스코드](https://github.com/GoodayTH/MFC_dot_edit)

---

<img src="mfc_dot_edit_Image.png" width="50%" height="50%">

```c
// Dlg.h
COLORREF m_dot_color[Y_COUNT][X_COUNT];
CPen m_grid_pen;
COLORREF m_left_color, m_right_color;
CRect m_left_rect, m_right_rect;
```

```c
CMFCApplication2Dlg::CMFCApplication2Dlg(CWnd* pParent /*=nullptr*/)
	: CDialogEx(IDD_MFCAPPLICATION2_DIALOG, pParent),
	m_grid_pen(PS_SOLID, 1, RGB(220, 220, 220))
{
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);

	for (int y = 0; y < Y_COUNT; y++) {
		for (int x = 0; x < X_COUNT; x++) {
			m_dot_color[y][x] = RGB(255, 255, 255);
		}
	}

	m_left_color = RGB(0, 0, 255);
	m_right_color = RGB(255, 255, 255);
}
```

```c
BOOL CMFCApplication2Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.
	 GetDlgItem(IDC_LEFT_COLOR_BTN)->GetWindowRect(&m_left_rect);
	 ScreenToClient(m_left_rect);

	 m_left_rect.left -= 10;
	 m_left_rect.right = m_left_rect.left + 5;

	 GetDlgItem(IDC_RIGHT_COLOR_BTN)->GetWindowRect(&m_right_rect);
	 ScreenToClient(m_right_rect);

	 m_right_rect.left -= 10;
	 m_right_rect.right = m_right_rect.left + 5;

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication2Dlg::OnPaint()
{
	CPaintDC dc(this); // 그리기를 위한 디바이스 컨텍스트입니다.

	if (IsIconic())
	{
        // ...
	}
	else
	{
		CPen * p_old_pen = dc.SelectObject(&m_grid_pen);
		CBrush * p_old_brush = dc.GetCurrentBrush();
		// CBrush temp_brush;

		dc.SelectStockObject(DC_BRUSH);

		for (int y = 0; y < Y_COUNT; y++) {
			for (int x = 0; x < X_COUNT; x++) {
				if (dc.GetDCBrushColor() != m_dot_color[y][x]) {
					dc.SetDCBrushColor(m_dot_color[y][x]);
				}
				//temp_brush.CreateSolidBrush(m_dot_color[y][x]);
				//dc.SelectObject(&temp_brush);
				dc.Rectangle(x*RECT_INTERVAL, y*RECT_INTERVAL, 
					RECT_INTERVAL +1+x* RECT_INTERVAL, 
					RECT_INTERVAL +1+y* RECT_INTERVAL);
				//temp_brush.DeleteObject();
			}
		}

		dc.SetDCBrushColor(m_left_color);
		dc.Rectangle(m_left_rect);

		dc.SetDCBrushColor(m_right_color);
		dc.Rectangle(m_right_rect);

		dc.SelectObject(p_old_pen);
		dc.SelectObject(p_old_brush);
		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication2Dlg::OnMouseMove(UINT nFlags, CPoint point)
{
	if (nFlags & (MK_LBUTTON |MK_RBUTTON)) {
		int x = point.x / RECT_INTERVAL;
		int y = point.y / RECT_INTERVAL;

		if (x < X_COUNT && y < Y_COUNT) {

			if (nFlags&MK_LBUTTON) {
				m_dot_color[y][x] = m_left_color;
			}
			else {
				m_dot_color[y][x] = m_right_color;
			}
			CClientDC dc(this);

			CPen * p_old_pen = dc.SelectObject(&m_grid_pen);
			CGdiObject * p_old_brush = dc.SelectStockObject(DC_BRUSH);
			
			dc.SetDCBrushColor(m_dot_color[y][x]);
			dc.Rectangle(x*RECT_INTERVAL, y*RECT_INTERVAL,
						RECT_INTERVAL + 1 + x * RECT_INTERVAL,
						RECT_INTERVAL + 1 + y * RECT_INTERVAL);

			dc.SelectObject(p_old_pen);
			dc.SelectObject(p_old_brush);
		}
	}

	CDialogEx::OnMouseMove(nFlags, point);
}
```

```c
void CMFCApplication2Dlg::OnBnClickedLeftColorBtn()
{
	CColorDialog ins_dlg;

	ins_dlg.m_cc.Flags = ins_dlg.m_cc.Flags | CC_FULLOPEN | CC_RGBINIT;
	ins_dlg.m_cc.rgbResult = m_left_color;

	if (IDOK == ins_dlg.DoModal())
	{
		m_left_color = ins_dlg.GetColor();
		InvalidateRect(m_left_rect, FALSE);
	}
}


void CMFCApplication2Dlg::OnBnClickedRightColorBtn()
{
	CColorDialog ins_dlg;

	ins_dlg.m_cc.Flags = ins_dlg.m_cc.Flags | CC_FULLOPEN| CC_RGBINIT;
	ins_dlg.m_cc.rgbResult = m_right_color;

	if (IDOK == ins_dlg.DoModal())
	{
		m_right_color = ins_dlg.GetColor();
		InvalidateRect(m_right_rect, FALSE);
	}
}
```