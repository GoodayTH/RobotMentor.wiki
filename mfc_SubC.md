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

### 참고사이트

* [참고사이트](http://www.tipssoft.com/bulletin/board.php?bo_table=FAQ&wr_id=648)<br>