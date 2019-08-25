* [소스코드](https://github.com/GoodayTH/WIN32_Step_20)
* [유투부](https://www.youtube.com/watch?v=FhYZnzvf5BM&list=PLiZvlxkcLhaneey7UCTAruwfPyJZPWTg8&index=20)

---

<img src="win32_step_20_1.png" width="50%" height="50%">

---

> 도구 -> Spy++를 통해 해당 윈도우의 정보를 얻는다.

<img src="win32_step_20_2.png" width="50%" height="50%">

<img src="win32_step_20_3.png" width="50%" height="50%">

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_DESTROY) {
		PostQuitMessage(0);
	}
	else if (uMsg == WM_LBUTTONDOWN) {
		// FindWindow(L"Notepad", L"제목 없음 - 메모장");
		HWND h_find_wnd = FindWindow(L"Notepad", NULL);

		if (NULL != h_find_wnd) {
			HWND h_edit_wnd = FindWindowEx(h_find_wnd, NULL, L"Edit", NULL);

			if (NULL != h_edit_wnd) {
				wchar_t str[256];
				SendMessage(h_edit_wnd, WM_GETTEXT, 256, (LPARAM)str);
				SendMessage(h_edit_wnd, WM_SETTEXT, 0, (LPARAM)L"안녕하세요");
				MessageBox(hWnd, str, L"에디트에 적힌 내용", MB_OK);
			}
		}
	}
		

	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```