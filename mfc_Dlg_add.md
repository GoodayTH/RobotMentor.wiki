* [소스코드](https://github.com/GoodayTH/MFC_Modal_Dlg)

---

> 새로운 대화상자를 추가할 때 Visible 속성은 항상 True로 변경!

### Modal Dlg 생성

<img src="mfc_Dlg_add_Image_01.png" height="70%" width="70%">

> 기본 대화상자에서 숫자를 입력 후 '대화상자실행'버튼을 누르면 새로운 대화상자가 열리면서 입력 받은 숫자를 전시
>
> 새로운 대화상자에서 숫자를 변경 후 '확인'버튼을 누르면 기존 대화상자에 변경한 숫자가 적용됨
>
> 새로운 대화상자에서 '종료'버튼을 누르면 기존 대화상자에 0 전시

> 새로운 대화상자를 리소스 탐색기에서 생성 후 클래스를 만든다(다이얼로그를 더블클릭하면 생성됨)

```c
// newDlg.h
private:
	int m_num;

public:
	void SetNum(int a_num) {
		m_num = a_num;
	}
	int GetNum() {
		return m_num;
	}
	virtual BOOL OnInitDialog();
	afx_msg void OnBnClickedOk();
	afx_msg void OnBnClickedExitBtn();
```

```c
BOOL newDlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// TODO:  여기에 추가 초기화 작업을 추가합니다.

	SetDlgItemInt(IDC_CH_NUM_EDIT, m_num);

	return TRUE;  // return TRUE unless you set the focus to a control
				  // 예외: OCX 속성 페이지는 FALSE를 반환해야 합니다.
}


void newDlg::OnBnClickedOk()
{
	m_num = GetDlgItemInt(IDC_CH_NUM_EDIT);

	CDialogEx::OnOK();
}


void newDlg::OnBnClickedExitBtn()
{
	EndDialog(20);
}
```

```c
#include "newDlg.h"

void CMFCApplication1Dlg::OnBnClickedShowdlgBtn()
{
	int num = GetDlgItemInt(IDC_PR_NUM_EDIT);

	newDlg ins_dlg;

	// 정형대화상자 실행
	ins_dlg.SetNum(num);
	int result = ins_dlg.DoModal();
	if (IDOK == result) {
		SetDlgItemInt(IDC_PR_NUM_EDIT, ins_dlg.GetNum());
	}
	else if (20 == result) {
		SetDlgItemInt(IDC_PR_NUM_EDIT, 0);
	}

	
}
```