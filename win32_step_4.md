* [소스코드](https://github.com/GoodayTH/WIN32_Step_4)
* [유투브](https://www.youtube.com/watch?v=kUNmArMaUes&list=PLiZvlxkcLhaneey7UCTAruwfPyJZPWTg8&index=4)

---

<img src="win32_step_4_1.png" width="50%" height="50%">

---

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_DESTROY) PostQuitMessage(0);
	else if (uMsg == WM_MOUSEMOVE) {
		if (wParam & MK_LBUTTON) {
			HDC h_dc = GetDC(hWnd);

			//int x = lParam & 0x0000FFFF;			// 하위 16비트 값 분리
			//int y = (lParam >> 16) & 0x0000FFFF;	// 상위 16비트 값 분리
			int x = LOWORD(lParam);
			int y = HIWORD(lParam);

			if (MK_CONTROL & wParam) Ellipse(h_dc, x - 15, y - 15, x + 15, y + 15);
			else Rectangle(h_dc, x - 15, y - 15, x + 15, y + 15);

			ReleaseDC(hWnd, h_dc);
		}
	}

	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```

<img src="win32_step_4_2.png" width="50%" height="50%">

---

> 선은 어떻게 그리나?

```c
int g_is_clicked = 0;
int g_x = 0, g_y = 0;

LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_DESTROY) PostQuitMessage(0);
	else if (uMsg == WM_LBUTTONDOWN) {
		g_is_clicked = 1;
		g_x = GET_X_LPARAM(lParam);
		g_y = GET_Y_LPARAM(lParam);

	}
	else if (uMsg == WM_LBUTTONUP) {
		g_is_clicked = 0;
	}
	else if (uMsg == WM_MOUSEMOVE) {
		if (g_is_clicked == 1) {
			HDC h_dc = GetDC(hWnd);

			MoveToEx(h_dc, g_x, g_y, NULL);
			int x = GET_X_LPARAM(lParam);
			int y = GET_Y_LPARAM(lParam);
			LineTo(h_dc, x, y);

			g_x = x;
			g_y = y;

			ReleaseDC(hWnd, h_dc);
		}
	}

	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```

<img src="win32_step_4_1.png" width="50%" height="50%">