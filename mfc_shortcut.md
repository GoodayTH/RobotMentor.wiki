* [소스코드](https://github.com/GoodayTH/MFC_ShortCut)

---

> Ctrl + C를 누르면 특정동작을 하게 만들어보자.

#### 단축키 추가

<img src="mfc_shortcut_2.png" width="50%" height="50%">

> 리소스 뷰 -> 리소스 추가 -> Accelerator 추가

<img src="mfc_shortcut_3.png" width="50%" height="50%">

> Accelerator 우클릭 후 다음 키 캡처 선택 -> Ctrl + c를 누른다.

<img src="mfc_shortcut_4.png" width="50%" height="50%">

> 다시 Acclerator 우클릭 후 이벤트 처리기 마법사 실행

<img src="mfc_shortcut_5.png" width="50%" height="50%">

```c
// Dlg.h
HACCEL m_acc_key;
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
	m_acc_key = ::LoadAccelerators(AfxGetInstanceHandle(), MAKEINTRESOURCE(IDR_MY_ACC));

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
BOOL CMFCApplication1Dlg::PreTranslateMessage(MSG* pMsg)
{
	if (::TranslateAccelerator(m_hWnd, m_acc_key, pMsg)) return TRUE;

	return CDialogEx::PreTranslateMessage(pMsg);
}
```

```c
void CMFCApplication1Dlg::OnEditClearCmd()
{
	// Something Do
}
```