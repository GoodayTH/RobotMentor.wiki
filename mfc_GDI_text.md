```c
StringFormat SF;
long lfontsize = 30;
int x = 10;
int y = 10;
int width = 100;
int height = 50;

CDC* pdc = GetDC();

Graphics G(pdc->GetSafeHdc());
G.SetTextRenderingHint(Gdiplus::TextRenderingHintAntiAlias);

Gdiplus::Font F(L"Palatino Linotype Bold", lfontsize, FontStyleBold, UnitPixel);

RectF R(x, y, width, height);

SF.SetAlignment(StringAlignmentCenter);
SF.SetLineAlignment(StringAlignmentCenter);

SolidBrush B(Color(0, 0, 0));
G.DrawString(_T("text"), -1, &F, R, &SF, &B);
ReleaseDC(pdc);
```

---

### 참고사이트

* [사이트](https://m.blog.naver.com/PostView.nhn?blogId=kyuhgmi&logNo=40133820018&proxyReferer=https%3A%2F%2Fwww.google.com%2F)