* [소스코드](https://github.com/GoodayTH/MFC_CImage)

---

> CImage Ctrl을 이용하여 이미지 출력

```c
BOOL CMFCApplication1Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	m_my_image.Load(L"test.png");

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
		// 투명도 확인을 위한 사각형 출력
		dc.FillSolidRect(100, 100, 200, 200, RGB(0, 0, 255));

		int w = m_my_image.GetWidth();
		int h = m_my_image.GetHeight();
		// m_my_image.Draw(dc, 0, 0, w/2, h/2);		// 원본 그림이 w/2, h/2만큼 작게 출력된다.
		// m_my_image.Draw(dc, 0, 0, w*2, h*2);		//원본 그림이 w*2, h*2만큼 크게 출력된다.
		m_my_image.Draw(dc, 0, 0, 200, 200, 50, 50, 200, 200);		// 그림의 일부만 그린다.
		// m_my_image.Draw(dc, 0, 0, 200*2, 200*2, 50, 50, 200, 200);	// 위 그림을 2배 확대한다.
		// 0, 0,은 출력좌표
		// CDialogEx::OnPaint();

		m_my_image.AlphaBlend(dc, 0, 0, 100);		// 투명도를 설정한다.
		m_my_image.Draw(dc, m_pos.x - 50, m_pos.y - 50, 100, 100, m_pos.x - 50, m_pos.y - 50, 100, 100);
		// 클릭한 지점을 다시 그린다.

		m_my_image.Draw(dc, w, 0, 100*2, 100*2, m_pos.x - 50, m_pos.y - 50, 100, 100);
		// 클릭한 지점을 확대해서 그린다.
	}
}
```

```c
void CMFCApplication1Dlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	m_pos = point;
	Invalidate();

	CDialogEx::OnLButtonDown(nFlags, point);
}
```

---

### Example 2

```c
// Dlg.h
CImage m_mem_view;
```

```c
// OnInitDialog
CRect r;
GetClientRect(r);

m_mem_view.Create(r.Width(), r.Height(), 32);
```

```c
// OnPaint()
CPaintDC dc(this);
// ...
m_mem_view.Draw(dc, 0, 0);
```

```c
// OnTimer
if (nIDEvent == 1) {
	HDC h_dc = m_mem_view.GetDC();
	CDC * p_dc = CDC::FromHandle(h_dc);

	CBrush fill_brush, *p_old_brush = p_dc->GetCurrentBrush();
	p_dc->FillSolidRect(0, 0, m_mem_view.GetWidth(), m_mem_view.GetHeight(), RGB(220, 220, 220));
	p_dc->Ellips(//..);
	
	m_mem_view.ReleaseDC();
}
```