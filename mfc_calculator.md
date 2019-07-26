* [소스코드](https://github.com/GoodayTH/MFC_Calculator)

---

### 버튼의 숫자 입력받아 출력

![이미지](mfc_calculator_image_01.png)

```c
// Dlg.h
void OnSetNum(UINT a_ctrl_id);
```

```c
// Dlg.cpp
BEGIN_MESSAGE_MAP(CMFCApplication4Dlg, CDialogEx)
	ON_WM_PAINT()
	ON_WM_QUERYDRAGICON()
	ON_BN_CLICKED(IDOK, &CMFCApplication4Dlg::OnBnClickedOk)
	ON_COMMAND_RANGE(IDC_BUTTON_1, IDC_BUTTON_9, OnSetNum)
END_MESSAGE_MAP()

// ...

void CMFCApplication4Dlg::OnSetNum(UINT a_ctrl_id)
{
	int num = GetDlgItemInt(IDC_SHOW_EDIT);
	SetDlgItemInt(IDC_SHOW_EDIT,  a_ctrl_id - IDC_BUTTON_0 + num * 10);
}
```

---

### 에디트 컨트롤에 기능 몇 가지 추가

![이미지](mfc_calculator_image_02.png)

> Read Only : True
>
> Align Text : Center

---

### 숫자 폰트 변경

![이미지](mfc_calculator_image_03.png)

```c
// Dlg.h
CFont m_font;
```

```c
// Dlg.cpp
// OnInitDlg()
m_font.CreatePointFont(240, L"굴림");
GetDlgItem(IDC_SHOW_EDIT)->SetFont(&m_font);
```

---

### 사칙연산 기능 추가

> 소스코드 참고
