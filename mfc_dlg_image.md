* [소스코드](https://github.com/GoodayTH/MFC_Dlg_Image)

---

<img src="mfc_dlg_image_image_01.png" width="70%" height="70%">

> 선택을 통해 이미지 선택 다이얼로그로 이미지를 선택하면 선택된 이미지가 다이얼로그에 전시됨.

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
		if (image.IsNull() != 0) {
			dc.SetStretchBltMode(COLORONCOLOR);
			image.Draw(dc, m_rect);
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

	Invalidate(FALSE);
}
```