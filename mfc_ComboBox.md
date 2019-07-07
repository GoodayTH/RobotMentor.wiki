> 콤보박스 입력막기

```c
CWnd *p_combo = GetDlgItem(IDC_COMBO1);
HWND h_wnd = ::FindWindowEx(p_combo->m_hWnd, NULL, _T("Edit"), NULL);
if(NULL != h_wnd) ((CEdit *)CWnd::FromHandle(h_wnd))->SetReadOnly(TRUE);
```

---

### 참고사이트

* [참고사이트](http://hongdani.tistory.com/16)<br>