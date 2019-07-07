```c
// MFC 다이얼로그 이동 막기

void 대화상자::OnWindowPosChanging(WINDOWPOS FAR* lpwndpos) 
{ 
  CDialog::OnWindowPosChanging(lpwndpos); 
} 

// 를 아래로 변경

void 대화상자::OnWindowPosChanging(WINDOWPOS FAR* lpwndpos) 
{ 
    ::setwindowpost(NULL,0,0,1280,800);
    // 위치를 지정 이후 
    
    lpwndpos->flags |= SWP_NOMOVE; 
    CDialog::OnWindowPosChanging(lpwndpos); 
} 
```

---

### 참고사이트

* [참고사이트](http://tipssoft.com/bulletin/board.php?bo_table=old_bbs&wr_id=146)