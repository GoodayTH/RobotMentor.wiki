* [소스코드](https://github.com/GoodayTH/MFC_scroll_bar)

---

<img src="mfc_scrollbar_1_Image.png" width="50%" height="50%">

<img src="mfc_scrollbar_2_Image.png" width="50%" height="50%">

> 스크롤바를 넣는 방법은 다이얼로그의 속성에 Vertical Scrollbar 를 True로 두면된다.

> 스크롤 메시지를 처리해 줘야한다.

<img src="mfc_scrollbar_3_Image.png" width="50%" height="50%">

```c
void CMFCApplication1Dlg::OnVScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
	if (pScrollBar == NULL)	// 컨트롤로 만들어진 스크롤바의 경우 아이디가 있지만, 다이얼로그에 만들어진 스크롤 바는 아이디가 없다
	{
		int scroll_pos = GetScrollPos(SB_VERT), min = 0, max = 0;
		GetScrollRange(SB_VERT, &min, &max);

		switch (nSBCode) {
		// 스크롤바 화살표 클릭
		case SB_LINEDOWN :
			if(scroll_pos < max) SetScrollPos(SB_VERT, ++scroll_pos);
			break;
		case SB_LINEUP :
			if (scroll_pos > min) SetScrollPos(SB_VERT, --scroll_pos);
			break;
		// 스크롤바 자체를 클릭
		case SB_PAGEDOWN:
			if (scroll_pos + 24 < max) SetScrollPos(SB_VERT, scroll_pos + 24);
			break;
		case SB_PAGEUP:
			if (scroll_pos - 24 > min) SetScrollPos(SB_VERT, scroll_pos - 24);
			break;
		// 스크롤바 잡고 드레그
		case SB_THUMBPOSITION:
		case SB_THUMBTRACK:
			SetScrollPos(SB_VERT, nPos);
			break;
		}
	}

	CDialogEx::OnVScroll(nSBCode, nPos, pScrollBar);
}
```

```c
void CMFCApplication1Dlg::OnSize(UINT nType, int cx, int cy)
{
	CDialogEx::OnSize(nType, cx, cy);

	CRect r;
	GetClientRect(r);
	SetScrollRange(SB_VERT, 0, 8 * 9 * 24 - r.Height(), 0);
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
		CString str;
		int count = 0;
		dc.SetBkMode(TRANSPARENT);
		dc.SetTextColor(RGB(255, 0, 0));
		int scroll_pos = GetScrollPos(SB_VERT);

		for (int dan = 2; dan <= 9; dan++) {
			for (int i = 1; i < 9; i++) {
				str.Format(L"%d * %d = %d", dan, i, dan * 2);
				dc.TextOut(10, count*24- scroll_pos, str);
				count++;
			}
		}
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

	CRect r;
	GetClientRect(r);
	SetScrollRange(SB_VERT, 0, 8*9*24-r.Height(), 0);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```