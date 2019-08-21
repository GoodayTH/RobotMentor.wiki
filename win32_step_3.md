* [강의](https://www.youtube.com/watch?v=eTfO4gaER5A&list=PLiZvlxkcLhaneey7UCTAruwfPyJZPWTg8&index=3)
* [소스코드](https://github.com/GoodayTH/WIN32_Step_3)
* [상세설명](https://blog.naver.com/tipsware/221119578422)

---

<img src="win32_step_3_1.png" width="50%" height="50%">

---

> GDI에 어떤식으로 그림을 그리는지에 대한 설명은 아래사이트를 참조하자.
>
> [참고사이트](https://blog.naver.com/tipsware/221059977193)

---

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_DESTROY) PostQuitMessage(0);
	else if (uMsg == WM_LBUTTONDOWN) {
		// 왼쪽 마우스 클릭
		HDC h_dc = GetDC(hWnd);

		Rectangle(h_dc, 10, 10, 200, 200);
		ReleaseDC(hWnd, h_dc);
	}

	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```

<img src="win32_step_3_2.png" width="50%" height="50%">

---

> 마우스 클릭 위치에 그려보자.

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_DESTROY) PostQuitMessage(0);
	else if (uMsg == WM_LBUTTONDOWN) {
		// 왼쪽 마우스 클릭
		HDC h_dc = GetDC(hWnd);

		//int x = lParam & 0x0000FFFF;			// 하위 16비트 값 분리
		//int y = (lParam >> 16) & 0x0000FFFF;	// 상위 16비트 값 분리
		int x = LOWORD(lParam);
		int y = HIWORD(lParam);
        // GET_X_LPARAM(lParam);
        // 도 동일하게 동작하지만 #include <Windowsx.h>를 해줘야함.

		Rectangle(h_dc, x - 15, y - 15, x + 15, y + 15);
		ReleaseDC(hWnd, h_dc);
	}

	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```

<img src="win32_step_3_3.png" width="50%" height="50%">

---

> Ctrl을 누르면 원이 그려지게 만들어보자.

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_DESTROY) PostQuitMessage(0);
	else if (uMsg == WM_LBUTTONDOWN) {
		// 왼쪽 마우스 클릭
		HDC h_dc = GetDC(hWnd);

		//int x = lParam & 0x0000FFFF;			// 하위 16비트 값 분리
		//int y = (lParam >> 16) & 0x0000FFFF;	// 상위 16비트 값 분리
		int x = LOWORD(lParam);
		int y = HIWORD(lParam);

		if(MK_CONTROL & wParam) Ellipse(h_dc, x - 15, y - 15, x + 15, y + 15);
		else Rectangle(h_dc, x - 15, y - 15, x + 15, y + 15);

		ReleaseDC(hWnd, h_dc);
	}

	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```

<img src="win32_step_3_4.png" width="50%" height="50%">