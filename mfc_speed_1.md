* [소스코드](https://github.com/GoodayTH/MFC_My_Wnd_1)

---

<img src="mfc_speed_1_1.png" width="50%" height="50%">

---

### 나만의 컨트롤 생성

> CWnd의 ProgressStatusWnd 생성

<img src="mfc_speed_1_2.png" width="50%" height="50%">

```c
// Dlg.h
#include "ProgressStatusWnd.h"
// ...
ProgressStatusWnd m_status_wnd;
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

	m_status_wnd.Create(NULL, NULL, WS_CHILD | WS_VISIBLE | WS_BORDER, CRect(0, 0, 100, 100), this, 2005);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

---

### 좌표를 Picture Ctrl으로 받아보자.

<img src="mfc_speed_1_3.png" width="50%" height="50%">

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
	GetDlgItem(IDC_STATIC_RECT)->GetWindowRect(r);
	ScreenToClient(r);
	m_status_wnd.CreateEx(WS_EX_STATICEDGE, NULL, NULL, WS_CHILD | WS_VISIBLE, r, this, 2005);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

<img src="mfc_speed_1_4.png" width="50%" height="50%">

---

### 기본적 네모 그리기

```c
// ProgressStatusWnd.h
CImage m_draw_image;
CDC m_draw_dc;
```

```c
int ProgressStatusWnd::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
	if (CWnd::OnCreate(lpCreateStruct) == -1)
		return -1;

	CRect r;
	GetClientRect(r);

	m_draw_image.Create(r.Width(), r.Height(), 32);
	m_draw_dc.Attach(m_draw_image.GetDC());

	for (int y = 0; y < Y_COUNT; y++) {
		for (int x = 0; x < X_COUNT; x++) {
			m_draw_dc.Rectangle(x * WIDTH, y * HEIGHT, (x + 1)*WIDTH, (y + 1)*HEIGHT);
		}
	}

	return 0;
}
```

```c
void ProgressStatusWnd::OnDestroy()
{
	CWnd::OnDestroy();

	m_draw_dc.DeleteDC();
	m_draw_image.ReleaseDC();
	m_draw_image.Destroy();
}
```

```c
void ProgressStatusWnd::OnPaint()
{
	CPaintDC dc(this);

	m_draw_image.Draw(dc, 0, 0);
}
```

<img src="mfc_speed_1_5.png" width="50%" height="50%">

---

### 네모에 색상 넣기

```c
// ProgressStatusWnd.h
CBrush m_normal_brush, m_error_brush, m_no_data_brush;
CPen m_nomal_pen, m_error_pen, m_no_data_pen;
```

```c
int ProgressStatusWnd::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
	if (CWnd::OnCreate(lpCreateStruct) == -1)
		return -1;

	CRect r;
	GetClientRect(r);

	m_draw_image.Create(r.Width(), r.Height(), 32);
	m_draw_dc.Attach(m_draw_image.GetDC());

	m_normal_brush.CreateSolidBrush(RGB(0, 255, 128));
	m_error_brush.CreateSolidBrush(RGB(255, 0, 128));
	m_no_data_brush.CreateSolidBrush(RGB(64, 64, 64));

	m_normal_pen.CreatePen(PS_SOLID, 1, RGB(0, 200, 100));
	m_error_pen.CreatePen(PS_SOLID, 1, RGB(200, 0, 100));
	m_no_data_pen.CreatePen(PS_SOLID, 1, RGB(192, 192, 192));

	m_draw_dc.SelectObject(&m_no_data_brush);
	m_draw_dc.SelectObject(&m_no_data_pen);

	for (int y = 0; y < Y_COUNT; y++) {
		for (int x = 0; x < X_COUNT; x++) {
			m_draw_dc.Rectangle(x * WIDTH, y * HEIGHT, (x + 1)*WIDTH, (y + 1)*HEIGHT);
		}
	}

	return 0;
}
```

<img src="mfc_speed_1_6.png" width="50%" height="50%">

---

### y축을 보여지는 개수만 그리기

```c
int ProgressStatusWnd::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
	if (CWnd::OnCreate(lpCreateStruct) == -1)
		return -1;

	CRect r;
	GetClientRect(r);

	m_draw_image.Create(r.Width(), r.Height(), 32);
	m_draw_dc.Attach(m_draw_image.GetDC());

	m_normal_brush.CreateSolidBrush(RGB(0, 255, 128));
	m_error_brush.CreateSolidBrush(RGB(255, 0, 128));
	m_no_data_brush.CreateSolidBrush(RGB(64, 64, 64));

	m_normal_pen.CreatePen(PS_SOLID, 1, RGB(0, 200, 100));
	m_error_pen.CreatePen(PS_SOLID, 1, RGB(200, 0, 100));
	m_no_data_pen.CreatePen(PS_SOLID, 1, RGB(192, 192, 192));

	m_draw_dc.SelectObject(&m_no_data_brush);
	m_draw_dc.SelectObject(&m_no_data_pen);

	m_display_y_count = r.Height() / HEIGHT;

	for (int y = 0; y < m_display_y_count; y++) {
		for (int x = 0; x < X_COUNT; x++) {
			m_draw_dc.Rectangle(x * WIDTH, y * HEIGHT, (x + 1)*WIDTH, (y + 1)*HEIGHT);
		}
	}

	return 0;
}
```

<img src="mfc_speed_1_7.png" width="50%" height="50%">

> 하지만 안그려지는 부분이 생긴다.

```c
m_display_y_count = r.Height() / HEIGHT;
if (r.Height() % HEIGHT) m_display_y_count++;
```

<img src="mfc_speed_1_8.png" width="50%" height="50%">

---

### 데이터 삽입하기

<img src="mfc_speed_1_9.png" width="50%" height="50%">

> 시작 버튼을 통해서 데이터 삽입 시작

```c
void CMFCApplication1Dlg::OnBnClickedStartBtn()
{
	SetTimer(1, 30, NULL);
	m_pos_progress.SetPos(0);
}
```

```c
void CMFCApplication1Dlg::OnBnClickedEndBtn()
{
	KillTimer(1);
}
```

```c
void CMFCApplication1Dlg::OnTimer(UINT_PTR nIDEvent)
{
	if (nIDEvent == 1) {
		m_pos_progress.OffsetPos(1);
		if (0 == m_status_wnd.SetData(rand() % 100)) {
			// 쌓을 수 있는 메모리를 초과
			OnBnClickedEndBtn();
			MessageBox(L"작업이 완료되었습니다.", L"작업 완료", MB_ICONINFORMATION);
		}
	}

	CDialogEx::OnTimer(nIDEvent);
}
```

```c
// ProgressStatusWnd.h
struct ProgressData
{
	int data;
	int status;			// 0 미처리, 1 정상, 2 오류
};

//...

int m_display_y_count, m_count = 0;
//ProgressData **mp_data;
ProgressData *mp_data;
```

```c
int ProgressStatusWnd::SetData(int a_data)
{
	if (m_count < X_COUNT * Y_COUNT) {
		(mp_data + m_count)->data = a_data;
		if (a_data > 3 && a_data << 97) {
			// Error 없음
			(mp_data + m_count)->status = 1;
		}
		else {
			// Error
			(mp_data + m_count)->status = 2;
		}
		m_count++;
		return 1;
	}
	return 0;
}
```

```c
int ProgressStatusWnd::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
	if (CWnd::OnCreate(lpCreateStruct) == -1)
		return -1;

	// 2차원 메모리 할당
	// mp_data = new ProgressData *[Y_COUNT];
	// for (int i = 0; i < Y_COUNT; i++) *(mp_data + i) = new ProgressData[X_COUNT];
	mp_data = new ProgressData [Y_COUNT*X_COUNT];


	CRect r;
	GetClientRect(r);

	m_draw_image.Create(r.Width(), r.Height(), 32);
	m_draw_dc.Attach(m_draw_image.GetDC());

	m_normal_brush.CreateSolidBrush(RGB(0, 255, 128));
	m_error_brush.CreateSolidBrush(RGB(255, 0, 128));
	m_no_data_brush.CreateSolidBrush(RGB(64, 64, 64));

	m_normal_pen.CreatePen(PS_SOLID, 1, RGB(0, 200, 100));
	m_error_pen.CreatePen(PS_SOLID, 1, RGB(200, 0, 100));
	m_no_data_pen.CreatePen(PS_SOLID, 1, RGB(192, 192, 192));

	m_draw_dc.SelectObject(&m_no_data_brush);
	m_draw_dc.SelectObject(&m_no_data_pen);

	m_display_y_count = r.Height() / HEIGHT;
	if (r.Height() % HEIGHT) m_display_y_count++;

	for (int y = 0; y < m_display_y_count; y++) {
		for (int x = 0; x < X_COUNT; x++) {
			m_draw_dc.Rectangle(x * WIDTH, y * HEIGHT, (x + 1)*WIDTH, (y + 1)*HEIGHT);
		}
	}

	return 0;
}
```

```c
void ProgressStatusWnd::OnDestroy()
{
	CWnd::OnDestroy();

	m_draw_dc.DeleteDC();
	m_draw_image.ReleaseDC();
	m_draw_image.Destroy();

	m_normal_brush.DeleteObject();
	m_error_brush.DeleteObject();
	m_no_data_brush.DeleteObject();

	m_normal_pen.DeleteObject();
	m_error_pen.DeleteObject();
	m_no_data_pen.DeleteObject();

	// for (int i = 0; i < Y_COUNT; i++) delete[] * (mp_data + i);
	// delete[] mp_data;
	delete[] mp_data;
}
```

---

### 삽입된 데이터 전시하기

<img src="mfc_speed_1_10.png" width="50%" height="50%">

```c
int ProgressStatusWnd::SetData(int a_data)
{
	if (m_count < X_COUNT * Y_COUNT) {
		(mp_data + m_count)->data = a_data;
		if (a_data > 3 && a_data << 97) {
			// Error 없음
			(mp_data + m_count)->status = 1;
		}
		else {
			// Error
			(mp_data + m_count)->status = 2;
		}
		RedrawData();
		m_count++;
		Invalidate(FALSE);
		return 1;
	}
	return 0;
}
```

```c
void ProgressStatusWnd::RedrawData()
{
	ProgressData * p = mp_data + m_count;

	if (p->status == 1) {
		m_draw_dc.SelectObject(&m_normal_brush);
		m_draw_dc.SelectObject(&m_normal_pen);
	}
	else {
		m_draw_dc.SelectObject(&m_error_brush);
		m_draw_dc.SelectObject(&m_error_pen);
	}

	int y = m_count / X_COUNT, x = m_count % X_COUNT;
	m_draw_dc.Rectangle(x * WIDTH, y * HEIGHT, (x + 1)*WIDTH, (y + 1)*HEIGHT);
}
```

---

### 아래쪽 데이터까지 전시

> 우선 수직 스크롤 추가

```c
BOOL CMFCApplication1Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	srand((unsigned int)time(NULL));
	m_pos_progress.SetRange(0, X_COUNT*Y_COUNT);

	CRect r;
	GetDlgItem(IDC_STATIC_RECT)->GetWindowRect(r);
	ScreenToClient(r);
	m_status_wnd.CreateEx(WS_EX_STATICEDGE, NULL, NULL, WS_CHILD | WS_VISIBLE | WS_VSCROLL, r, this, 2005);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void ProgressStatusWnd::OnVScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
	if (pScrollBar == NULL) {
		ProcessScroll(nSBCode, nPos, SB_VERT);
		RedrawAllData();
		Invalidate(FALSE);
	}

	CWnd::OnVScroll(nSBCode, nPos, pScrollBar);
}
```

```c
void ProgressStatusWnd::ProcessScroll(UINT nSBCode, UINT nPos, int a_scroll_type)
{
	if (nSBCode == SB_THUMBPOSITION || nSBCode == SB_THUMBTRACK) {
		SetScrollPos(a_scroll_type, nPos);
	}
	else {
		int scroll_pos = GetScrollPos(a_scroll_type), min = 0, max = 0;
		GetScrollRange(a_scroll_type, &min, &max);
		switch (nSBCode) {
		case SB_LINEDOWN:
			if (scroll_pos < max) SetScrollPos(a_scroll_type, ++scroll_pos);
			break;
		case SB_LINEUP:
			if (scroll_pos < max) SetScrollPos(a_scroll_type, --scroll_pos);
			break;
		case SB_PAGEDOWN:
			if (scroll_pos + 100 < max) SetScrollPos(a_scroll_type, scroll_pos + 100);
			break;
		case SB_PAGEUP:
			if (scroll_pos - 100 > min) SetScrollPos(a_scroll_type, scroll_pos - 100);
			break;
		}
	}
}
```

```c
void ProgressStatusWnd::RedrawAllData()
{
	int scroll_pos = GetScrollPos(SB_VERT);
	ProgressData * p = mp_data + scroll_pos*X_COUNT;

	for (int y = 0; y < m_display_y_count; y++) {
		for (int x = 0; x < X_COUNT; x++) {
			if (p->status == 1) {
				m_draw_dc.SelectObject(&m_normal_brush);
				m_draw_dc.SelectObject(&m_normal_pen);
			}
			else if(p->status==2) {
				m_draw_dc.SelectObject(&m_error_brush);
				m_draw_dc.SelectObject(&m_error_pen);
			}
			else {
				m_draw_dc.SelectObject(&m_no_data_brush);
				m_draw_dc.SelectObject(&m_no_data_pen);
			}

			m_draw_dc.Rectangle(x * WIDTH, y * HEIGHT, (x + 1)*WIDTH, (y + 1)*HEIGHT);
			p++;
		}
	}
}
```

> 스크롤 되는 부분 처리 추가

```c
void ProgressStatusWnd::RedrawData()
{
	ProgressData * p = mp_data + m_count;

	if (p->status == 1) {
		m_draw_dc.SelectObject(&m_normal_brush);
		m_draw_dc.SelectObject(&m_normal_pen);
	}
	else {
		m_draw_dc.SelectObject(&m_error_brush);
		m_draw_dc.SelectObject(&m_error_pen);
	}

	int scroll_pos = GetScrollPos(SB_VERT);
	int y = m_count / X_COUNT - scroll_pos, x = m_count % X_COUNT;
	m_draw_dc.Rectangle(x * WIDTH, y * HEIGHT, (x + 1)*WIDTH, (y + 1)*HEIGHT);
}
```

---

### 마지막 깨지는 데이터 처리

<img src="mfc_speed_1_11.png" width="50%" height="50%">

```c
int ProgressStatusWnd::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
	if (CWnd::OnCreate(lpCreateStruct) == -1)
		return -1;

	// 2차원 메모리 할당
	// mp_data = new ProgressData *[Y_COUNT];
	// for (int i = 0; i < Y_COUNT; i++) *(mp_data + i) = new ProgressData[X_COUNT];
	mp_data = new ProgressData [Y_COUNT*X_COUNT];
	memset(mp_data, 0, sizeof(ProgressData)*Y_COUNT*X_COUNT);

	CRect r;
	GetClientRect(r);

	m_draw_image.Create(r.Width(), r.Height(), 32);
	m_draw_dc.Attach(m_draw_image.GetDC());

	m_normal_brush.CreateSolidBrush(RGB(0, 255, 128));
	m_error_brush.CreateSolidBrush(RGB(255, 0, 128));
	m_no_data_brush.CreateSolidBrush(RGB(64, 64, 64));

	m_normal_pen.CreatePen(PS_SOLID, 1, RGB(0, 200, 100));
	m_error_pen.CreatePen(PS_SOLID, 1, RGB(200, 0, 100));
	m_no_data_pen.CreatePen(PS_SOLID, 1, RGB(192, 192, 192));

	m_draw_dc.SelectObject(&m_no_data_brush);
	m_draw_dc.SelectObject(&m_no_data_pen);

	m_display_y_count = r.Height() / HEIGHT;
	if (r.Height() % HEIGHT) m_display_y_count++;


	SetScrollRange(SB_VERT, 0, Y_COUNT - m_display_y_count, 0);     // 여기 추가

	for (int y = 0; y < m_display_y_count; y++) {
		for (int x = 0; x < X_COUNT; x++) {
			m_draw_dc.Rectangle(x * WIDTH, y * HEIGHT, (x + 1)*WIDTH, (y + 1)*HEIGHT);
		}
	}

	return 0;
}
```

---

### 마지막 반쯤 나온 사각형 처리

<img src="mfc_speed_1_12.png" width="50%" height="50%">

```c
void ProgressStatusWnd::RedrawAllData()
{
	int scroll_pos = GetScrollPos(SB_VERT), fix_y = 0;
	ProgressData * p = mp_data + scroll_pos * X_COUNT;

	if (scroll_pos == (Y_COUNT - m_display_y_count)) {
		CRect r;
		GetClientRect(r);
		if (r.Height() % HEIGHT) fix_y = 10 - r.Height() % HEIGHT;
	}
	else {
		// 마지막 페이지
		p = mp_data + (Y_COUNT - m_display_y_count) * X_COUNT;
	}

	for (int y = 0; y < m_display_y_count; y++) {
		for (int x = 0; x < X_COUNT; x++) {
			if (p->status == 1) {
				m_draw_dc.SelectObject(&m_normal_brush);
				m_draw_dc.SelectObject(&m_normal_pen);
			}
			else if(p->status==2) {
				m_draw_dc.SelectObject(&m_error_brush);
				m_draw_dc.SelectObject(&m_error_pen);
			}
			else {
				m_draw_dc.SelectObject(&m_no_data_brush);
				m_draw_dc.SelectObject(&m_no_data_pen);
			}

			m_draw_dc.Rectangle(x * WIDTH, y * HEIGHT - fix_y, (x + 1)*WIDTH, (y + 1)*HEIGHT - fix_y);
			p++;
		}
	}
}
```

---

### 자동 스크롤 기능 추가

```c
void CMFCApplication1Dlg::OnTimer(UINT_PTR nIDEvent)
{
	if (nIDEvent == 1) {
		m_pos_progress.OffsetPos(1);
		if (0 == m_status_wnd.SetData(rand() % 100, m_cur_pos_check.GetCheck())) {
			// 쌓을 수 있는 메모리를 초과
			OnBnClickedEndBtn();
			MessageBox(L"작업이 완료되었습니다.", L"작업 완료", MB_ICONINFORMATION);
		}
	}

	CDialogEx::OnTimer(nIDEvent);
}
```

```c
int ProgressStatusWnd::SetData(int a_data, int a_cur_pos_check)
{
	if (m_count < X_COUNT * Y_COUNT) {
		(mp_data + m_count)->data = a_data;
		if (a_data > 3 && a_data << 97) {
			// Error 없음
			(mp_data + m_count)->status = 1;
		}
		else {
			// Error
			(mp_data + m_count)->status = 2;
		}

		if (a_cur_pos_check == 1 && !((m_count + 1) % X_COUNT)) {
			MoveCurrentPos();
		}

		RedrawData();
		m_count++;
		Invalidate(FALSE);
		return 1;
	}
	return 0;
}
```

```c
void ProgressStatusWnd::MoveCurrentPos()
{
	int scroll_pos = GetScrollPos(SB_VERT);
	int y = (m_count + 1) / X_COUNT;

	if (y < scroll_pos || y >= scroll_pos + m_display_y_count - 1) {
		int new_pos = y - 2;
		int max, min;
		GetScrollRange(SB_VERT, &min, &max);
		if (new_pos < min) new_pos = min;
		else if (new_pos > max) new_pos = max;

		if (scroll_pos != new_pos) {
			SetScrollPos(SB_VERT, new_pos);
			RedrawAllData();
		}
	}
}
```

---

### 시작버튼을 누르면 현재 갱신중인 데이터 전시

<img src="mfc_speed_1_1.png" width="50%" height="50%">

```c
void CMFCApplication1Dlg::OnBnClickedPosCheck()
{
	if (m_cur_pos_check.GetCheck()) {
		m_status_wnd.MoveCurrentPos();
		m_status_wnd.Invalidate(FALSE);
	}
}
```