* [소스코드](https://github.com/GoodayTH/WIN32_Step_21)
* [유투부](https://www.youtube.com/watch?v=nhE3SmtrSKY&list=PLiZvlxkcLhaneey7UCTAruwfPyJZPWTg8&index=21)

---

<img src="win32_step_21_1.png" width="50%" height="50%">

---

> 우선 카톡방의 Spy++를 살펴보자.

<img src="win32_step_21_2.png" width="50%" height="50%">

> 대화상자는 많은 윈도우에서 찾기에 단순 대화상자로 찾으면 위험할 수 있다.

<img src="win32_step_21_3.png" width="50%" height="50%">

<img src="win32_step_21_4.png" width="50%" height="50%">

> 글 적는 부분이 RitchEdit인데 이걸 기준으로 찾으면 되겠다.

---

> 추가) PostMessage를 쓸 때 내가 쓸 메시지만 보고 싶다면??

<img src="win32_step_21_5.png" width="50%" height="50%">

> 메시지 옵션에서 내가 볼 메시지만 선택

<img src="win32_step_21_6.png" width="50%" height="50%">

> 내가 누른 메시지만 출력된다
>
> 보고싶은 메시지 우클릭 후 속성 클릭

<img src="win32_step_21_7.png" width="50%" height="50%">

> wParam, lParam 무엇을 입력해야하는지 정보가 나온다.

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_DESTROY) {
		PostQuitMessage(0);
	}
	else if (uMsg == WM_LBUTTONDOWN) {
		HWND h_find_wnd = NULL;
		while (h_find_wnd = FindWindowEx(NULL, h_find_wnd, L"#32770", NULL)) {
			HWND h_edit_wnd = FindWindowEx(h_find_wnd, NULL, L"RichEdit20W", NULL);
			if (h_edit_wnd != NULL) {
				SendMessage(h_edit_wnd, WM_SETTEXT, 0, (LPARAM)L"안녕하세요");
				// SendMessage는 동기식으로 메시지를 즉각 처리
				Sleep(200);		// 너무빨리 엔터를 치면 딜레이를 넣음
				PostMessage(h_edit_wnd, WM_KEYDOWN, 0x0000000D, 0x001C001);	// 엔터키를 누름
				PostMessage(h_edit_wnd, WM_KEYDOWN, 0x0000000D, 0xC01C001);	// 엔터키를 누름
				// PostMessage는 메시지 큐에 메시지를 넣는다.(안전)
				break;
			}
		}
	}
		
	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```