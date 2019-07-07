```c
BOOL ClinsooServerStarterDlg::OnInitDialog()
{
    CDialogEx::OnInitDialog();
    
    // 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
    //  프레임워크가 이 작업을 자동으로 수행합니다.
    SetIcon(m_hIcon, TRUE);// 큰 아이콘을 설정합니다.
    SetIcon(m_hIcon, FALSE);// 작은 아이콘을 설정합니다.
    
    // TODO: 여기에 추가 초기화 작업을 추가합니다.
    ShowWindow(SW_SHOWMINIMIZED);
    PostMessage(WM_SHOWWINDOW, FALSE, SW_OTHERUNZOOM);
    
    return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

---

### 참고사이트

* [참고사이트](https://linsoo.co.kr/archives/13725)<br>