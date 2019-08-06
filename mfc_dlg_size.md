* [소스코드](https://github.com/GoodayTH/MFC_Dlg_Size)

---

<img src="mfc_dlg_size_Image.png" width="70%" height="70%">

> 버튼을 누르면 이미지 확대

```c
// Dlg.h
CImage m_image;
int m_cx_margin, m_cy_margin, m_top_margin;
int m_zoom_level = 2;
```

```c
void CMFCApplication1Dlg::OnPaint()
{
	CPaintDC dc(this); // 그리기를 위 디바이스 컨텍스트입니다.

	if (IsIconic())
	{
        // ...
	}
	else
	{
		// 그냥 출력
		//m_image.Draw(dc, 0, 0);

		// 2배 출력
		m_image.Draw(dc, 2, 2+ m_top_margin, m_image.GetWidth()*m_zoom_level, m_image.GetHeight()*m_zoom_level);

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

	SetBackgroundColor(RGB(168, 168, 0));

	m_image.Load(L"test.png");

	CRect win_rect, client_rect;
	GetWindowRect(win_rect);
	GetClientRect(client_rect);

	m_cx_margin = win_rect.Width() - client_rect.Width() + 4;
	m_cy_margin = win_rect.Height() - client_rect.Height() + 4;

	GetDlgItem(IDC_BUTTON2)->GetWindowRect(win_rect);
	ScreenToClient(win_rect);

	m_top_margin = win_rect.bottom;

	SetWindowPos(NULL, 0, 0, m_image.GetWidth()*m_zoom_level+m_cx_margin, m_image.GetHeight()*m_zoom_level+m_cy_margin + m_top_margin, SWP_NOMOVE);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication1Dlg::OnBnClickedButton2()
{
	m_zoom_level = 2;
	SetWindowPos(NULL, 0, 0, m_image.GetWidth()*m_zoom_level + m_cx_margin, m_image.GetHeight()*m_zoom_level + m_cy_margin + m_top_margin, SWP_NOMOVE);

	Invalidate();
}

void CMFCApplication1Dlg::OnBnClickedButton4()
{
	m_zoom_level = 4;
	SetWindowPos(NULL, 0, 0, m_image.GetWidth()*m_zoom_level + m_cx_margin, m_image.GetHeight()*m_zoom_level + m_cy_margin + m_top_margin, SWP_NOMOVE);

	Invalidate();
}

void CMFCApplication1Dlg::OnBnClickedButton8()
{
	m_zoom_level = 8;
	SetWindowPos(NULL, 0, 0, m_image.GetWidth()*m_zoom_level + m_cx_margin, m_image.GetHeight()*m_zoom_level + m_cy_margin + m_top_margin, SWP_NOMOVE);

	Invalidate();
}
```