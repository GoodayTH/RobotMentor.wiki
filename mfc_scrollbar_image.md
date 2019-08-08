* [소스코드]()

---

<img src="mfc_scrollbar_image_1.png" width="50%" height="50%">

> 이미지를 그대로 출력하여 스크롤바를 통해서 제어해보자.

```c
//image.Draw(dc, m_rect);
image.Draw(dc, 0, 0);
```

---

<img src="mfc_scrollbar_image_2.png" width="50%" height="50%">

> 우선 다이얼로그에 스크롤바를 넣자

```c
void CMFCApplication6Dlg::OnPaint()
{
	CPaintDC dc(this); // 그리기를 위한 디바이스 컨텍스트입니다.

	if (IsIconic())
	{
        // ...
	}
	else
	{
		if (image.IsNull() == 0) {
			dc.SetStretchBltMode(COLORONCOLOR);
			//image.Draw(dc, m_rect);

			int scroll_x_pos = GetScrollPos(SB_HORZ);
			int scroll_y_pos = GetScrollPos(SB_VERT);

			//image.Draw(dc, -scroll_x_pos, -scroll_y_pos);
			image.Draw(dc, 0,0,m_rect.Width(), m_rect.Height(),
				scroll_x_pos, scroll_y_pos, m_rect.Width(), m_rect.Height());
		}

		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication6Dlg::OnBnClickedSlectBtn()
{
	wchar_t name_filter[] = L"모든 파일(*.*)|*.*|Jpeg 파일(*.jpg)|*.jpg|PNG 파일(*.png)|*.png||";
	CFileDialog ins_dlg(TRUE, L"jpg", L"*.jpg", OFN_HIDEREADONLY | OFN_NOCHANGEDIR, name_filter);
	ins_dlg.m_ofn.nFilterIndex = 2;

	if (IDOK == ins_dlg.DoModal()) {
		GetClientRect(m_rect);
		if (!image.IsNull()) {
			image.Destroy();
		}
		image.Load(ins_dlg.GetPathName());

		SetScrollRange(SB_HORZ, 0, image.GetWidth() - m_rect.Width(),0);
		SetScrollRange(SB_VERT, 0, image.GetHeight() - m_rect.Height(), 0);
		Invalidate(FALSE);
	}
}
```

```c
void CMFCApplication6Dlg::OnSize(UINT nType, int cx, int cy)
{
	CDialogEx::OnSize(nType, cx, cy);

	//GetClientRect(m_rect);
	m_rect.right = cx;
	m_rect.bottom = cy;

	if (!image.IsNull()) {
		SetScrollRange(SB_HORZ, 0, image.GetWidth() - m_rect.Width(), 0);
		SetScrollRange(SB_VERT, 0, image.GetHeight() - m_rect.Height(), 0);
	}

	Invalidate(FALSE);
}
```

```c
void CMFCApplication6Dlg::OnVScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
	if(pScrollBar == NULL) ProcessScroll(nSBCode, nPos, SB_VERT);

	CDialogEx::OnVScroll(nSBCode, nPos, pScrollBar);
}


void CMFCApplication6Dlg::OnHScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
	if (pScrollBar == NULL) ProcessScroll(nSBCode, nPos, SB_HORZ);
	
	CDialogEx::OnHScroll(nSBCode, nPos, pScrollBar);
}


void CMFCApplication6Dlg::ProcessScroll(UINT nSBCode, UINT nPos, int a_scroll_type)
{
	int scroll_pos = GetScrollPos(a_scroll_type), min = 0, max = 0;
	GetScrollRange(a_scroll_type, &min, &max);

	switch (nSBCode) {
		// 스크롤바 화살표 클릭
	case SB_LINEDOWN:
		if (scroll_pos < max) SetScrollPos(a_scroll_type, ++scroll_pos);
		break;
	case SB_LINEUP:
		if (scroll_pos > min) SetScrollPos(a_scroll_type, --scroll_pos);
		break;
		// 스크롤바 자체를 클릭
	case SB_PAGEDOWN:
		if (scroll_pos + 24 < max) SetScrollPos(a_scroll_type, scroll_pos + 24);
		break;
	case SB_PAGEUP:
		if (scroll_pos - 24 > min) SetScrollPos(a_scroll_type, scroll_pos - 24);
		break;
		// 스크롤바 잡고 드레그
	case SB_THUMBPOSITION:
	case SB_THUMBTRACK:
		SetScrollPos(a_scroll_type, nPos);
		break;
	}
	Invalidate(FALSE);
}
```