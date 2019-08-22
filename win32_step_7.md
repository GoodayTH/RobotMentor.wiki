* [소스코드](https://github.com/GoodayTH/WIN32_Step_7)
* [유투브](https://www.youtube.com/watch?v=oTIxK9o7kyk&list=PLiZvlxkcLhaneey7UCTAruwfPyJZPWTg8&index=7)
* [WM_CREATE 사용법](https://blog.naver.com/tipsware/221123732393)
* [BitBlt 사용법](https://blog.naver.com/tipsware/220994341959)

---

<img src="win32_step_7_1.png" width="50%" height="50%">

---

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_DESTROY) PostQuitMessage(0);
	else if (uMsg == WM_LBUTTONDOWN) {
		// HDC h_screen_dc = ::GetDC(NULL);
		HDC h_screen_dc = ::GetWindowDC(NULL);
		HDC h_dc = GetDC(hWnd);

		//BitBlt(h_dc, 0, 0, 300, 200, h_screen_dc, 0, 0, SRCCOPY);
        BitBlt(h_dc, 0, 0, 300, 200, h_screen_dc, 0, 0, SRCINVERT;  // 색상반전

		ReleaseDC(hWnd, h_dc);
		ReleaseDC(NULL, h_screen_dc);
	}

	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```