> Button을 예로 들겠음

```c
#include "MyButton.h"

private:
    MyButton m_my_btn;

    m_my_btn.SubclassDlgItem(IDC_MY_BTN, this);
```

```c
// 클릭 다운이 발생한 경우
void MyButton::OnLButtonDown(UINT nFlags, CPoint point) 
{
    // 부모 윈도우 즉, 다이얼로그의 핸들을 얻어서 WM_COMMAND 메세지를 발생시킨다.
    // WM_COMMAND의 wParam에 들어갈 ID는 해당 컨트롤의 리소스값 + 10000이고
    // lParam에 들어갈 값은 이 윈도우 즉, 버튼의 핸들이다.
    GetParent()->PostMessage(WM_COMMAND, GetDlgCtrlID() + 10000, (LPARAM)m_hWnd);
    
    CButton::OnLButtonDown(nFlags, point);
}
```

```c
// 클릭 업이 발생한 경우
void MyButton::OnLButtonUp(UINT nFlags, CPoint point) 
{
    // 다이얼로그에 WM_COMMAND 메세지를 발생시킨다.
    GetParent()->PostMessage(WM_COMMAND, GetDlgCtrlID() + 10001, (LPARAM)m_hWnd);
    
    CButton::OnLButtonUp(nFlags, point);
}
```

---

### 김성엽 MFC 강의

> EditBox value 받기

```c
// EditBox value 받아 증가
void CMyMFCDlg::OnClickedIncBtn()
{
    int value = GetDlgItemInt(IDC_VALUE_EDIT);
    SetDlgItemInt(IDC_VALUE_EDIT, value + 1);
}

// EditBox value 받아 감소
void CMyMFCDlg::OnBnClickedDecBtn()
{
    int value = GetDlgItemInt(IDC_VALUE_EDIT);
    SetDlgItemInt(IDC_VALUE_EDIT, value - 1);
}
```

> SubClassing을 위한 클래스 생성
>
> 클래스마법사에서 CButton을 상속하는 클래스로 생성해야함.

```c
// MyBtn.h
#pragma once

class MyBtn : public CButton
{
    DECLARE_DYNAMIC(MyBtn)

public:
    MyBtn();
    virtual ~MyBtn();

protected:
    DECLARE_MESSAGE_MAP();
};
```

```c
// MyBtn.cpp
#include "stdafx.h"
#include "MyMFC.h"
#include "MyBtn.h"

IMPLEMENT_DYNAMIC(MyBtn, CButton)

MyBtn::MyBtn()
{

}

MyBtn::~MyBtn()
{
    
}

BEGIN_MESSAGE_MAP(MyBtn, CButton)
END_MESSAGE_MAP()
```

> MyBtn에 새로운 기능 추가
>
> 클래스 속성에서 함수를 추가하면 소스코드 작성을 줄일 수 있다.

```c
// MyBtn.h
#pragma once

class MyBtn : public CButton
{
    DECLARE_DYNAMIC(MyBtn)

public:
    MyBtn();
    virtual ~MyBtn();

protected:
    DECLARE_MESSAGE_MAP();

public:
    afx_msg void OnLButtonDown(UINT nFlags, CPoint point);
    afx_msg void OnLButtonUp(UINT nFlags, CPoint point);
    afx_msg void OnTimer(UINT_PTR nIDEvent);
};
```

```c
// MyBtn.cpp
#include "stdafx.h"
#include "MyMFC.h"
#include "MyBtn.h"

IMPLEMENT_DYNAMIC(MyBtn, CButton)

MyBtn::MyBtn()
{

}

MyBtn::~MyBtn()
{
    
}

BEGIN_MESSAGE_MAP(MyBtn, CButton)
    ON_WM_LBUTTONDOWN()
    ON_WM_LBUTTONUP()
    ON_WM_TIMER()
END_MESSAGE_MAP()

void MyBtn::OnLButtonDown(UINT nFlags, CPoint point)
{
    SetTimer(1, 500, NULL);
    CButton::OnLButtonDown(nFlags, point);
}

void MyBtn::OnLButtonUp(UINT nFlags, CPoint point)
{
    KillTimer(1);
    KillTimer(2);
    CButton::OnLButtonUp(nFlags, point);
}

void MyBtn::OnTimer(UINT_PTR nIDEvent)
{
    if (nIDEvent == 1) {
        KillTimer(1);
        SetTimer(2, 100, NULL);
    } else if (nIDEvent == 2) {
        GetParent()->SendMessage(WM_COMMAND, MAKEWPARAM(GetDlgCtrlID(), 20000), (LPARAM)m_hWnd);
    }
    CButton::OnTimer(nIDEvent);
}
```

> MyBtn 사용하기

```c
BOOL CMyMFCDlg::OnInitDialog()
{
    CDialogEx::OnInitDialg();
    // ...

    m_inc_btn.SubclassDlgItem(IDC_INC_BTN, this);
    m_dec_btn.SubclassDlgItem(IDC_DEC_BTN, this);
}
```

> 클래스 마법사에서 OnCommand 함수를 추가해서 사용

```c
BOOL CMyMFCDlg::OnCommand(WPARAM wParam, LPARAM lParam)
{
    if(HIWORD(wParam) == 20000) {
        int value = GetDlgItemInt(IDC_VALUE_EDIT);

        if(LOWORD(wParam) == IDC_INC_BTN) value++;
        else value--;

        SetDlgItemInt(IDC_VALUE_EDIT, value);
    }

    return CDialogEx::OnCommaned(wParam, lParam);
}
```

---

### 참고사이트

* [참고사이트](http://www.tipssoft.com/bulletin/board.php?bo_table=FAQ&wr_id=648)<br>
* [참고사이트2](https://blog.naver.com/tipsware/221400029280)