* [소스코드](https://github.com/GoodayTH/MFC_five)

---

<img src="mfc_five_Image.png" width="50%" height="50%">

> 오목 프로그램 만들기(그림만)

```c
// Dlg.h
#define		X_COUNT			19
#define		Y_COUNT			19
#define		G_CX			30			// GRID X
#define		G_CX_H			G_CX/2		// GRID X/2

// ...

CPen m_grid_pen;
char m_step = 0;				// 0 - 흑 / 1 - 백
char m_dol[Y_COUNT][X_COUNT];	// 0 - 돌 없음 / 1 - 흑 / 2 - 백
```

```c
CMFCApplication1Dlg::CMFCApplication1Dlg(CWnd* pParent /*=nullptr*/)
	: CDialogEx(IDD_MFCAPPLICATION1_DIALOG, pParent),
	m_grid_pen(PS_SOLID, 1, RGB(144, 90, 40))
{
    // ...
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
		CBrush * p_old_brush = dc.GetCurrentBrush();
		CPen * p_old_pen = dc.SelectObject(&m_grid_pen);

		for (int i = 0; i < X_COUNT; i++) {
			
			// 수직선
			dc.MoveTo(G_CX_H + i * G_CX, G_CX_H);
			dc.LineTo(G_CX_H + i * G_CX, G_CX_H + (X_COUNT-1) * G_CX);
		
			// 수평선
			dc.MoveTo(G_CX_H, G_CX_H + i * G_CX);
			dc.LineTo(G_CX_H + (Y_COUNT-1) * G_CX, G_CX_H + i * G_CX);
		}

		for (int y = 0; y < Y_COUNT; y++) {
			for (int x = 0; x < X_COUNT; x++) {
				if (m_dol[y][x] != 0) {
					
					if (m_dol[y][x] == 1) dc.SelectStockObject(BLACK_BRUSH);
					else dc.SelectStockObject(WHITE_BRUSH);

					dc.Ellipse(x * G_CX, y * G_CX, x * G_CX + G_CX, y * G_CX + G_CX);
				}
			}
		}

		dc.SelectObject(p_old_brush);
		dc.SelectObject(p_old_pen);
		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication1Dlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	int x = point.x / G_CX;
	int y = point.y / G_CX;

	if (x < X_COUNT && y < Y_COUNT && m_dol[y][x] == 0) {
		m_dol[y][x] = m_step + 1;
		CClientDC dc(this);
		CGdiObject * p_old_brush;
		CPen * p_old_pen = dc.SelectObject(&m_grid_pen);
		if (m_step == 0) p_old_brush = dc.SelectStockObject(BLACK_BRUSH);
		else p_old_brush = dc.SelectStockObject(WHITE_BRUSH);

		dc.Ellipse(x * G_CX, y * G_CX, x * G_CX + G_CX, y * G_CX + G_CX);

		dc.SelectObject(p_old_brush);
		dc.SelectObject(p_old_pen);
		m_step = !m_step;
		
	}
	
	CDialogEx::OnLButtonDown(nFlags, point);
}
```