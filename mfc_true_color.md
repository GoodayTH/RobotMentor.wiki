* [소스코드]()

---

<img src="mfc_true_color_1.png" width="50%" height="50%">

---

```c
// Dlg.h
CImage m_color_image;
unsigned int * mp_color_pattern;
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

	m_color_image.Create(4096, 4096, 32);
	BITMAP bmp_info;
	GetObject((HBITMAP)m_color_image, sizeof(BITMAP), &bmp_info);
	mp_color_pattern = (unsigned int *)m_color_image.GetBits();
	mp_color_pattern += bmp_info.bmWidthBytes/sizeof(unsigned int) - 1;
	unsigned int * p = mp_color_pattern;
	for (int i = 0; i < 4096 * 4096; i++) {
		*p-- = i;
	}

	ShowWindow(SW_SHOWMAXIMIZED);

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
		m_color_image.Draw(dc, 0, 0);
		//CDialogEx::OnPaint();
	}
}
```

<img src="mfc_true_color_2.png" width="50%" height="50%">

---

