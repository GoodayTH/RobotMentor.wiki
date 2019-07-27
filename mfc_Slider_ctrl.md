* [소스코드](https://github.com/GoodayTH/MFC_Slider_Ctrl)

---

![이미지](mfc_Slider_ctrl_Image_01.png)

> 위 그림과 같이 Slider Ctrl를 구현해보자.

> 우선 Slider Ctrl과 List Ctrl을 변수추가함.

```c
BOOL CMFCApplication1Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	m_my_slider.SetRange(50, 150);
	// 범위를 50 ~ 150 지정
	m_my_slider.SetTicFreq(10);
	// Tic을 얼마마다 한 번씩 그릴지 지정

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

> 가장 간단하게 처리하는 방법 OnNMReleasedcaptureMySlider 함수를 생성 후 다음과 같이 쓴다.

```c
void CMFCApplication1Dlg::OnNMReleasedcaptureMySlider(NMHDR *pNMHDR, LRESULT *pResult)
{
	/*
	int pos = m_my_slider.GetPos();

	CString str;
	str.Format(L"%d", pos);
	int index = m_event_list.InsertString(-1, str);

	m_event_list.SetCurSel(index);
	*/

	*pResult = 0;
}
```

> 하지만 드래그와 키보드 처리가 안됨

```c
void CMFCApplication1Dlg::OnHScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
	// 섬세한 Slider Ctrl 컨트롤
	if (pScrollBar != NULL && pScrollBar->GetDlgCtrlID() == IDC_MY_SLIDER) {
		if (nSBCode == SB_THUMBTRACK) {
			// SB_THUMBTRACK : 마우스 드레그 처리
			CString str;
			str.Format(L"%d", nPos);
			int index = m_event_list.InsertString(-1, str);
			m_event_list.SetCurSel(index);
		}
		else if (nSBCode == SB_ENDSCROLL) {
			// SB_ENDSCROLL : 마우스 클릭이나 키보드 처리
			int pos = m_my_slider.GetPos();
			CString str;
			str.Format(L"%d", pos);
			int index = m_event_list.InsertString(-1, str);
			m_event_list.SetCurSel(index);
		}


	}
	CDialogEx::OnHScroll(nSBCode, nPos, pScrollBar);
}
```

> OnHScroll를 정의하여 쓰면 드래그 및 키보드 처리를 모두 할 수 있음.