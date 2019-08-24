* [소스코드](https://github.com/GoodayTH/WIN32_Step_16)
* [유투부](https://www.youtube.com/watch?v=MTSQ4AAlihU&list=PLiZvlxkcLhaneey7UCTAruwfPyJZPWTg8&index=16)
* [Timer에 대해서](https://blog.naver.com/tipsware/221128414845)

---

<img src="win32_step_16_1.png" width="50%" height="50%">

```c
int g_pos[2] = { 0, };

void CALLBACK MyMoveTimer(HWND hWnd, UINT nMsg, UINT_PTR nIDEvent, DWORD dwTime)
{
	g_pos[0]++;
    g_pos[0] = g_pos[0]++%300;
	//if (g_pos[0] >= 300) g_pos[0] = 0;		// 일정 범위 이상 넘어가면 원점복귀
	InvalidateRect(hWnd, NULL, TRUE);
}

LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_PAINT) {
		PAINTSTRUCT ps;
		HDC h_dc = BeginPaint(hWnd, &ps);

		Ellipse(h_dc, g_pos[0], 10, 100 + g_pos[0], 110);
		Ellipse(h_dc, g_pos[1], 100, 100 + g_pos[1], 210);

		EndPaint(hWnd, &ps);
		return 0;
	}
	else if (uMsg == WM_CREATE) {
		SetTimer(hWnd, 1, 500, MyMoveTimer);
		SetTimer(hWnd, 2, 200, NULL);		// WM_TIMER를 호출해준다.
		return 0;
	}
	else if (uMsg == WM_TIMER) {
		if (wParam == 2) {
			g_pos[1]++;
			InvalidateRect(hWnd, NULL, TRUE);
		}
	}
	else if (uMsg == WM_DESTROY) {
		KillTimer(hWnd, 1);
		KillTimer(hWnd, 2);
		PostQuitMessage(0);
	}
		

	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}

```