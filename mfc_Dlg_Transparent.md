* [소스코드](https://github.com/GoodayTH/MFC_Transparent)

---

![이미지](mfc_Dlg_Transparent_Image_01.png)

```c
BOOL CMFCApplication2Dlg::OnInitDialog()
{
    // ...

	// 특정 영역만 투명화 해보자.
	// SetLayeredWindowAttributes(RGB(255, 1, 7), 0, LWA_COLORKEY);
	// 다이얼로그의 RGB(255, 1, 7)라는 색상을 0 (완전투명)하게 색상기준으로(LWA_COLORKEY) 만들어 달라

	// 다이얼로그의 모든 영역을 투명화 해보자.
	SetLayeredWindowAttributes(0, 100, LWA_ALPHA);
	// 투명도 레인지는 0 ~ 255 사이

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
		dc.FillSolidRect(10, 10, 200, 200, RGB(255, 1, 7));
		
		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication2Dlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	CClientDC dc(this);
	dc.FillSolidRect(point.x - 10, point.y - 10, 20, 20, RGB(255, 1, 7));

	CDialogEx::OnLButtonDown(nFlags, point);
}
```

```c
void CMFCApplication2Dlg::OnRButtonDown(UINT nFlags, CPoint point)
{
	// Layered 속성을 실시간으로 확인/적용 하고 싶다면?
	int wnd_style = ::GetWindowLong(m_hWnd, GWL_EXSTYLE);

	if (!(wnd_style & WS_EX_LAYERED)) {
		// Layered 속성이 안돼어 있다면
		::SetWindowLong(m_hWnd, GWL_EXSTYLE, wnd_style | WS_EX_LAYERED);
	}

	CDialogEx::OnRButtonDown(nFlags, point);
}
```