* [소스코드](https://github.com/GoodayTH/MFC_timer_advanced)

---

![이미지](mfc_timer_advanced_Image_01.png)

```c
// Dlg.h
#define MAX_COUNT 50

struct CircleData
{
	int x, y;		// 중심점
	int r;			// 반지름
	COLORREF color;
};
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
		CircleData * p = m_list;
		CBrush fill_brush, *p_old_brush = dc.GetCurrentBrush;
		for (int i = 0; i < MAX_COUNT; i++) {
			// dc.Ellipse(m_list[i].x - m_list[i].r, m_list[i].y - m_list[i].r,
			//		m_list[i].x + m_list[i].r, m_list[i].y + m_list[i].r);

			// 위 연산을 좀 더 간단히
			fill_brush.CreateSolidBrush(p->color);
			//p_old_brush = dc.SelectObject(&fill_brush);
			dc.SelectObject(&fill_brush);
			dc.Ellipse(p->x - p->r, p->y - p->r, p->x + p->r, p->y + p->r);
			p++;

			dc.SelectObject(p_old_brush);
			fill_brush.DeleteObject();
		}
		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication1Dlg::OnTimer(UINT_PTR nIDEvent)
{
	
	if (nIDEvent == 1) {
		CRect r;
		GetClientRect(r);

		int w = r.Width(), h = r.Height();

		CircleData * p = m_list;
		for (int i = 0; i < MAX_COUNT; i++) {
			p->r--;
			if (p->r <= 0) {
				p->x = rand() % w;
				p->y = rand() % h;
				p->r = rand() % 40 + 10;		// 10 ~ 49
				p->color = RGB(rand() % 256, rand() % 256, rand() % 256);
			}
			p++;
		}
		Invalidate();

	}
	else {
		CDialogEx::OnTimer(nIDEvent);
	}
}
```