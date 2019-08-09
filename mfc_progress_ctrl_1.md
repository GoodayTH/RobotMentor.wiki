* [소스코드](https://github.com/GoodayTH/MFC_progress_ctrl_1)

---

<img src="mfc_progress_ctrl_1_1.png" width="50%" height="50%">

> progress ctrl 기본 사용법 + 나만의 progress ctrl만들기

---

```c
class TW_ProgressCtrl {
private:
	int m_pos, m_min, m_max;
	COLORREF m_bk_color, m_fore_color;
	CRect m_rect;

public:
	TW_ProgressCtrl() : m_rect(0, 0, 0, 0)
	{
		m_pos = 0;
		m_min = 0;
		m_max = 0;
		m_bk_color = RGB(0, 80, 160);
		m_fore_color = RGB(0, 160, 255);
	}

	CRect GetRect()
	{
		return m_rect;
	}

	void Update(CWnd * ap_parent) {
		ap_parent->InvalidateRect(m_rect, 0);
	}

	void Update(CWnd * ap_parent, int a_pos) {
		ap_parent->InvalidateRect(m_rect, 0);
		SetPos(a_pos);
	}

	void Create(CWnd * ap_parent, int a_quide_ctrl_id) {
		ap_parent->GetDlgItem(a_quide_ctrl_id)->GetWindowRect(m_rect);
		ap_parent->ScreenToClient(m_rect);
	}

	void Create(CRect a_rect) {
		m_rect = a_rect;
	}

	void SetRange(int a_min, int a_max) {
		if (a_min == a_max) return;
		if (a_max < m_min) {
			m_max = a_min;
			m_min = a_max;
		}
		m_max = a_max;
		m_min = a_min;
	}

	inline void SetPos(int a_pos) {
		m_pos = a_pos;
		if (m_min > a_pos) m_pos = m_min;
		else if (m_max < a_pos) m_pos = m_max;
	}

	int GetPos() {
		return m_pos;
	}

	void SetColor(COLORREF a_bk_color, COLORREF a_fore_color)
	{
		m_bk_color = a_bk_color;
		m_fore_color = a_fore_color;
	}

	void Draw(CDC * ap_dc) {
		int pos = m_pos * m_rect.Width() / (m_max-m_min);
		ap_dc->FillSolidRect(m_rect.left + pos, m_rect.top, m_rect.Width(), m_rect.Height(), m_bk_color);
		ap_dc->FillSolidRect(m_rect.left, m_rect.top, pos, m_rect.Height(), m_fore_color);
	}
};
```

```c
// Dlg.h
CProgressCtrl m_my_progress;
CRect m_user_rect;
TW_ProgressCtrl m_user_progress;
```

```c
BOOL CMFCApplication1Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.@

	//m_my_progress.SetRange(0, 200);
	SetTimer(1, 50, NULL);

	//GetDlgItem(IDC_USER_RECT)->GetWindowRect(m_user_rect);
	//ScreenToClient(m_user_rect);

	m_user_progress.Create(this, IDC_USER_RECT);
	m_user_progress.SetRange(0, 200);
	m_user_progress.SetColor(RGB(160, 50, 0), RGB(255, 220, 0));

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
		int pos = m_my_progress.GetPos()*2;
		dc.FillSolidRect(pos, 0, 100*2, 30, RGB(0,80,160));
		dc.FillSolidRect(0, 0, pos, 30, RGB(0, 80, 255));

		//pos = m_my_progress.GetPos() * m_user_rect.Width()/100;
		//dc.FillSolidRect(m_user_rect.left+pos, m_user_rect.top, m_user_rect.Width(), m_user_rect.Height(), RGB(0, 80, 160));
		//dc.FillSolidRect(m_user_rect.left, m_user_rect.top, pos, m_user_rect.Height(), RGB(0, 80, 255));

		m_user_progress.Draw(&dc);

		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication1Dlg::OnTimer(UINT_PTR nIDEvent)
{
	if (nIDEvent == 1) {
		int pos = m_my_progress.GetPos();
		pos = (pos + 1) % 101;
		m_my_progress.SetPos(pos);
		InvalidateRect(CRect(0,0,100*2,30),0);
		//InvalidateRect(m_user_rect, 0);
		//m_user_progress.SetPos(pos);
		//m_user_progress.Update(this);
		m_user_progress.Update(this, pos);
	}
	else {
		CDialogEx::OnTimer(nIDEvent);
	}
}


void CMFCApplication1Dlg::OnDestroy()
{
	CDialogEx::OnDestroy();

	KillTimer(1);
}
```