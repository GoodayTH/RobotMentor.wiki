* [소스코드](https://github.com/GoodayTH/WIN32_Step_22)
* [유투부](https://www.youtube.com/watch?v=sm1Wx4j_-Ss&list=PLiZvlxkcLhaneey7UCTAruwfPyJZPWTg8&index=22)

---

<img src="win32_step_22_1.png" width="50%" height="50%">

```c
HWND gh_talk_wnd, gh_edit_wnd;
HWND gh_chat_edit, gh_send_btn;

void FindTalkWindow()
{
	gh_talk_wnd = NULL;
	while (gh_talk_wnd = FindWindowEx(NULL, gh_talk_wnd, L"#32770", NULL)) {
		gh_edit_wnd = FindWindowEx(gh_talk_wnd, NULL, L"RichEdit20W", NULL);
		if (gh_edit_wnd != NULL) {
			break;
		}
	}
}

void SendChatData()
{
	if (gh_edit_wnd == NULL) return;

	wchar_t str[128];

	GetWindowText(gh_chat_edit, str, 128);

	SendMessage(gh_edit_wnd, WM_SETTEXT, 0, (LPARAM)str);
	// SendMessage는 동기식으로 메시지를 즉각 처리
	Sleep(200);		// 너무빨리 엔터를 치면 딜레이를 넣음
	PostMessage(gh_edit_wnd, WM_KEYDOWN, 0x0000000D, 0x001C001);	// 엔터키를 누름
	PostMessage(gh_edit_wnd, WM_KEYDOWN, 0x0000000D, 0xC01C001);	// 엔터키를 누름
	// PostMessage는 메시지 큐에 메시지를 넣는다.(안전)

}

LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_CREATE) {
		gh_chat_edit = CreateWindowEx(WS_EX_CLIENTEDGE, L"EDIT", NULL,
			WS_CHILD | WS_VISIBLE | WS_BORDER | ES_AUTOHSCROLL,
			5, 303, 532, 28, hWnd, (HMENU)25002, NULL, NULL);

		gh_send_btn = CreateWindow(L"Button", L"전송",
			WS_CHILD | WS_VISIBLE | BS_DEFPUSHBUTTON,
			540, 301, 80, 31, hWnd, (HMENU)25003, NULL, NULL);
		
		FindTalkWindow();

		return 0;
	}
	else if (uMsg == WM_COMMAND) {
		// 컨트롤을 클릭할시 발생하는 메시지
		if (LOWORD(wParam) == 25003) {
			SendChatData();
		}
	}
	else if (uMsg == WM_DESTROY) {
		DestroyWindow(gh_chat_edit);
		DestroyWindow(gh_send_btn);
		PostQuitMessage(0);
	}
	else if (uMsg == WM_LBUTTONDOWN) {
		//FindTalkWindow();
		//SendChatData();
	}
		
	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```