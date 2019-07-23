* [참고사이트](https://blog.naver.com/tipsware/221330852874)

---

### WIN32에서는 메시지처리를 다음과 같이 한다.

> 마우스를 클릭받고 네모를 그리는 예시를 들어보겠다.

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
    if(uMsg == WM_LBUTTONDOWN) {
        HDC h_dc = GetDC(hWnd);
        Rectangle(h_dc, 10, 10, 100, 100);
        ReleaseDC(hWnd, h_dc);
    } else if (uMsg == WM_DESTROY) {
        PostQuitMessage(0);
    }
    return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```

> `LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)` : 메시지 처리는 WndProc 함수를 이용하고 네가지 매개변수가 사용된다.
>
> `HDC h_dc = GetDC(hWnd);` : 윈도우 핸들의 DC를 받아온다.

---

### MFC에서는 어떻게 메시지 처리를 하나??

![이미지](mfc_Message_Image_01.png)

> WindowProc를 재 정의하여 사용한다.

```c
LRESULT CMFCApplication5Dlg::WindowProc(UINT message, WPARAM wParam, LPARAM lParam)
{
	// TODO: 여기에 특수화된 코드를 추가 및/또는 기본 클래스를 호출합니다.

	return CDialogEx::WindowProc(message, wParam, lParam);
}
```

> 재 정의 하면 위와 같고, 기존 WIN32와 차이점은 `HWND hWnd`가 없다는 점인데 Dlg에서는 m_hWnd로 정의 되어 있기에 사실 필요가 없다.

---

### WIN32 메시지 처리방법 Vs MFC 메시지 처리 방법

```c
LRESULT CMFCApplication5Dlg::WindowProc(UINT message, WPARAM wParam, LPARAM lParam)
{
    if(message == WM_LBUTTONDOWN) {
        if(wParam & MK_CONTROL) dc.Ellipse(10, 10, 100, 100);

        // MFC 권장 스타일
        CClientDC dc(this);
        dc.Rectangle(10, 10, 100, 100);

        // WIN32 스타일
        HDC h_dc = ::GetDC(m_hWnd);
        Rectangle(h_dc, 10, 10, 100, 100);
        ::ReleaseDC(m_hWnd, h_dc);

        // MFC 정통 스타일
        CDC * p_dc = GetDC();
        p_dc->Rectangle(10, 10, 100, 100);
        ReleaseDC(p_dc);
    }
    
	return CDialogEx::WindowProc(message, wParam, lParam);
}
```

> 참고로 WParam, lParam에 어떤 정보가 있는지 보고싶다면,
>
> WM_LBUTTONDOWN을 F1누르면 설명이 나온다.

![이미지](mfc_Message_Image_03.png)

---

### 또 다른 방법은 없나??

> 사실 이 방법이 MFC에서 가장 권장하는 방법이다.

![이미지](mfc_Message_Image_02.png)

```c
void CAboutDlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	// point.x, point.y 로 사용이 가능

    CClientDC dc(this);

    if(nFlags & MK_CONNTROL) dc.Ellipse(point.x - 30, point.y - 30, point.x + 30, point.y +30);

	CDialogEx::OnLButtonDown(nFlags, point);
}
```