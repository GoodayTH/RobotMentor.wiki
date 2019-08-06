* [소스코드](https://github.com/GoodayTH/MFC_Ploy_1)

---

<img src="mfc_poly_1_Image.png" width="50%" height="50%">

> 연속된 네모 도형 중 하나를 선택하면 색상을 변경하고 싶다.

```c
// Dlg.h
CBrush m_select_brush, m_unselect_brush;
CPen m_select_pen, m_unselect_pen;
int m_index = -1;		// 0 ~ 5
```

```c
void CMFCApplication1Dlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	if (point.y < 100) {
		/*
		m_index = -1;

		for (int i = 0; i < 6; i++) {
			if (point.x < 100 + i * 100) {
				m_index = i;
				break;
			}
		}
		*/

		// 코드를 간단히
		m_index = point.x / 100;
		if (m_index >= 6) m_index = -1;

		Invalidate(TRUE);
	}

	CDialogEx::OnLButtonDown(nFlags, point);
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
		CBrush * p_old_brush = dc.SelectObject(&m_unselect_brush);
		CPen * p_old_pen = dc.SelectObject(&m_unselect_pen);

		for (int i = 0; i < 6; i++) {
			dc.Rectangle(i*100, 0, 101+i*100, 100);
		}

		if (m_index != -1) {
			dc.SelectObject(&m_select_brush);
			dc.SelectObject(&m_select_pen);

			dc.Rectangle(m_index * 100, 0, 101 + m_index * 100, 100);
		}
		
		dc.SelectObject(p_old_brush);
		dc.SelectObject(p_old_pen);

		// CDialogEx::OnPaint();
	}
}
```