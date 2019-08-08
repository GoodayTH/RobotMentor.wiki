* [소스코드](https://github.com/GoodayTH/MFC_custom_window_2)

---

<img src="mfc_custom_window_2_1.png" width="50%" height="50%">

> 원을 그리고 가운데를 불투명하게 전시

---

<img src="mfc_custom_window_2_2.png" width="50%" height="50%">

> 투명도 설정을 위해서 Layered를 True로 둔다.

---

```c
BOOL CMFCApplication1Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	CRgn rgn;
	rgn.CreateEllipticRgn(0,0,200,200);
	SetWindowRgn(rgn, TRUE);

	SetBackgroundColor(RGB(0, 200, 255));

	SetLayeredWindowAttributes(RGB(255,0,0), 80, LWA_ALPHA | LWA_COLORKEY);
	// 붉은색은 투명하게 해달라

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
		dc.SelectStockObject(DC_BRUSH);
		dc.SetDCBrushColor(RGB(255, 0, 0));
		dc.SelectStockObject(NULL_PEN);
		dc.Ellipse(30, 30, 170, 170);

		CPen grid_pen(PS_DOT, 1, RGB(0, 0, 128));
		CPen * p_old_pen = dc.SelectObject(&grid_pen);
		dc.SetBkColor(TRANSPARENT);
		dc.MoveTo(100, 30);
		dc.LineTo(100, 170);
		dc.MoveTo(30, 100);
		dc.LineTo(170, 100);
		dc.SelectObject(p_old_pen);
		grid_pen.DeleteObject();
		// CDialogEx::OnPaint();
	}
}
```