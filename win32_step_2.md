* [소스코드](https://github.com/GoodayTH/WIN32_Step_2)
* [강의](https://www.youtube.com/watch?v=manKPoqyLUg&list=PLiZvlxkcLhaneey7UCTAruwfPyJZPWTg8&index=2)

---

* [참고사이트](https://blog.naver.com/tipsware/221028018666) : 자세한 설명은 여기 참조(꼭 읽어보고 시작)

<img src="win32_step_2_2.png" width="50%" height="50%">

<img src="win32_step_2_3.png" width="50%" height="50%">

> 생성된 프로젝트 cpp파일 내부를 아래와 같이 교체한다.

```c
LRESULT CALLBACK WndProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)
{
    if (uMsg == WM_DESTROY) PostQuitMessage(0);

    return DefWindowProc(hWnd, uMsg, wParam, lParam);
}

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow)
{
    WNDCLASS wc;

    wchar_t my_class_name[] = L"tipssoft";
    wc.cbClsExtra = NULL;
    wc.cbWndExtra = NULL;
    wc.hbrBackground = (HBRUSH)COLOR_WINDOW;
    wc.hCursor = LoadCursor(NULL, IDC_ARROW);
    wc.hIcon = LoadIcon(NULL, IDI_APPLICATION);
    wc.hInstance = hInstance;
    wc.lpfnWndProc = WndProc;
    wc.lpszClassName = my_class_name;
    wc.lpszMenuName = NULL;
    wc.style = CS_HREDRAW | CS_VREDRAW;

    RegisterClass(&wc);

    HWND hWnd = CreateWindow(my_class_name, L"www.tipssoft.com",
        WS_OVERLAPPEDWINDOW, 100, 90, 400, 350, NULL, NULL, hInstance, NULL);
    ShowWindow(hWnd, nCmdShow);
    UpdateWindow(hWnd);

    MSG msg;
    while (GetMessage(&msg, NULL, 0, 0)) {
        TranslateMessage(&msg);
        DispatchMessage(&msg);
    }

    return msg.wParam;
}
```

> 빌드 후 실행

<img src="win32_step_2_4.png" width="50%" height="50%">




