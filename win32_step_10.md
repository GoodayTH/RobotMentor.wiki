* [소스코드](https://github.com/GoodayTH/WIN32_Step_10)
* [유투부](https://www.youtube.com/watch?v=ub83TXWB3WQ&list=PLiZvlxkcLhaneey7UCTAruwfPyJZPWTg8&index=10)
* [GetStockObject에 대해서](https://blog.naver.com/tipsware/220988417978)
* [CreateSolidBrush에 대해서](https://blog.naver.com/tipsware/221121185151)
* [CreateHatchBrush에 대해서](https://blog.naver.com/tipsware/221121332281)

---

> GetStockObject : 자주사용하는 Object에 대해서는 Windows에서 기본적으로 지원한다.
>
> CreateSolidBrush, CreateHatchBrush : 내가 만드는 Object

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	if (uMsg == WM_DESTROY) PostQuitMessage(0);
	else if (uMsg == WM_LBUTTONDOWN) {
		HDC h_dc = GetDC(hWnd);

		HGDIOBJ h_old_brush = SelectObject(h_dc, GetStockObject(GRAY_BRUSH));
		Rectangle(h_dc, 20, 20, 80, 80);
		SelectObject(h_dc, GetStockObject(NULL_BRUSH));
		Rectangle(h_dc, 60, 60, 120, 120);
		SelectObject(h_dc, h_old_brush);

		ReleaseDC(hWnd, h_dc);
	}

	return DefWindowProc(hWnd, uMsg, wParam, lParam);
}
```

<img src="win32_step_10_1.png" width="50%" height="50%">

---

```c
HDC h_dc = GetDC(hWnd);

HBRUSH h_blue_brush = CreateSolidBrush(RGB(0, 0, 255));
HGDIOBJ h_old_brush = SelectObject(h_dc, h_blue_brush);
HPEN h_null_pen = CreatePen(PS_NULL, 0, RGB(0, 0, 0));
HGDIOBJ h_old_pen = SelectObject(h_dc, h_null_pen);
Rectangle(h_dc, 10, 10, 100, 100);
SelectObject(h_dc, h_old_brush);
SelectObject(h_dc, h_old_pen);
DeleteObject(h_blue_brush);
DeleteObject(h_null_pen);

ReleaseDC(hWnd, h_dc);
```

<img src="win32_step_10_2.png" width="50%" height="50%">

> 참고로 FillRect 함수를 쓰면 더 간단하게 구현이 됨.(홈페이지 참조)

```c
HDC h_dc = GetDC(hWnd);

HBRUSH h_blue_brush = CreateSolidBrush(RGB(0, 0, 255));

RECT r = {10, 10, 100, 100};
FillRect(h_dc, &r, h_blue,brush);

DeleteObject(h_blue_brush);
ReleaseDC(hWnd, h_dc);
```

---

```c
HDC h_dc = GetDC(hWnd);
HBRUSH h_brush;

// Brush의 속성을 비교하기 위해 사용할 Brush 객체에서 사용가능한 속성 명칭을 지정한다.
const char *p_style_string[6] = { "HS_BDIAGONAL", "HS_CROSS", "HS_DIAGCROSS", "HS_FDIAGONAL", "HS_HORIZONTAL", "HS_VERTICAL" };
// Brush의 속성을 비교하기 위해 사용할 Brush 객체의 속성 인자 값들을 지정한다.
int brush_style[6] = { HS_BDIAGONAL, HS_CROSS, HS_DIAGCROSS, HS_FDIAGONAL, HS_HORIZONTAL, HS_VERTICAL };
// 선의 경우 표시되지 않는 부분의 색상이 배경색으로 출력되지 않도록 배경색을 투명하게 하는 옵션을 설정한다.
SetBkMode(h_dc, TRANSPARENT);
// 현재 DC에 설정된 Brush 핸들 값을 얻는다.
HGDIOBJ h_old_brush = GetCurrentObject(h_dc, OBJ_BRUSH);


// 위에서 지정한 6가지의 속성별로 사각형을 그린다. 
for (int i = 0; i < 6; i++) {
    // Brush의 속성별 명칭을 화면에 출력한다.
    TextOutA(h_dc, 10, 10 + i * 30, p_style_string[i], strlen(p_style_string[i]));
    // 저장한 Brush의 속성값으로 파란색 Brush 객체를 생성한다.
    h_brush = CreateHatchBrush(brush_style[i], RGB(0, 0, 255));
    // DC에 생성한 Brush 객체를 연결한다.
    SelectObject(h_dc, h_brush);

    Rectangle(h_dc, 200, 5 + i * 30, 400, 30 + i * 30);  // 사각형 그리기

    // 사용이 끝난 Brush 객체는 제거한다.
    DeleteObject(h_brush);
}
// 기존에 사용하던 Brush 객체로 복구한다.
SelectObject(h_dc, h_old_brush);
```

<img src="win32_step_10_3.png" width="50%" height="50%">