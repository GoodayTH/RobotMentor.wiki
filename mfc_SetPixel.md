> 450 x 450 의 사각형을 SetPixel을 통해서 그려보자.

```c
CClientDC dc(this);

for(int y = 0; y < 400; y++) {
    for(int x = 0; x < 450; x++) {
        dc.SetPixel(x, y, RGB(0, 0, 255));
    }
}
```

![이미지](mfc_SetPixel_Image_01.png)

> 그려보면 알겠지만 속도가 엄청나게 느리다.(그려지는게 보일정도)

> 속도를 체크해보자.

```c
CClientDC dc(this);

int start_tick = GetTickCount();

for(int y = 0; y < 400; y++) {
    for(int x = 0; x < 450; x++) {
        dc.SetPixel(x, y, RGB(0, 0, 255));
    }
}

AddTimeToList(L"SetPixel 사용", GetTickCount() - start_tick);
```

```c
void AddTimeToList(const wchar_t *ap_msg, int a_time_value)
{
    CString str;
    str.Format(L"%s : %d", ap_msg, a_time_value);
    int index = m_msg_list.InsertString(-1, str);
    m_msg_list.SetCurSel(index);
}
```

---

> 참고할 점은 하드웨어 가속이 가능한 Direct2D와 같은 API를 쓰면 속도가 훨씬 개선된다는 점.
>
> 단, 하드웨어 가속이 불가능한 상황(서버 PC)와 같은경우는 결국 GDI를 써야하고 그럴때 어떻게 최적화 하는지에 대한 문제이다.

---

### SetPixelV 라는 함수도 있다던데??

```c
CClientDC dc(this);

for(int y = 0; y < 400; y++) {
    for(int x = 0; x < 450; x++) {
        dc.SetPixelV(x, y, RGB(0, 0, 255));
    }
}
```

> 속도는 SetPixel과 거의 차이가 없음...

> 어째야 하나????
>
> 메모리DC를 써보자.

----

```c
// Dlg.h
private:
    CImage m_my_image;
```

```c
// Dlg.cpp
// OnInitDialog()
m_my_image.Create(450, 400, 32);
HDC h_dc = m_my_image.GetDC();
CDC *p_dc = CDC::FromHandle(h_dc);
```

> `m_my_image.Create(450, 400, 32);` : 32비트 색상의 450 x 400의 비트맵 생성
>
> `CDC *p_dc = CDC::FromHandle(h_dc);` : h_dc에서 임시 객체를 받아와서 CDC를 만드는데 이런 방식은 위험하다. 언제 main thread에서 임시객체를 반환할지 모르기 때문이다.

```c
// Dlg.cpp
// OnInitDialog()
m_my_image.Create(450, 400, 32);
HDC h_dc = m_my_image.GetDC();
CDC dc;
dc.Attach(h_dc);
```

> 위와 같은 방식으로 사용하는것이 더 유리다.
>
> 단, 다쓰고 나면

```c
// OnDestroy()
dc.Detach();
m_my_image.ReleaseDC();
```

> 를 꼭 해줘야 한다.

> DC로 그려보자.

```c
CClientDC dc(this);

for(int y = 0; y < 400; y++) {
    for(int x = 0; x < 450; x++) {
        m_my_dc.SetPixel(x, y, RGB(0, 0, 255));
    }
}

m_my_image.Draw(dc, 0, 0);
```

> 속도가 엄청나게 빨라진다. 이유는??
>
> SetPixel을 직접 물리장치에 그리는 것과 dc에 그려놓고 한번에 뿌리는 것이 차이이다.

---

### 더 빠르게 해보자!

```c
// Dlg.h
private:
    unsigned int * mp_image_data;
```

```c
// OnInitDlg
mp_image_data = (unsigned int *)m_my_image.GetBits();
```

> `(unsigned int *)m_my_image.GetBits();` : CImage의 시작 주소를 반환
>
> 이런식으로 하는 이유는 비트맵이 32비트(a, r, g, b) 이고 각 색상은 8bits(1byte)를 갖기 때문

> BITMAP에서 받아와 보자

```c
// OnInitDlg
GetObject((HBITMAP)m_my_image, sizeof(BITMAP), &m_bmp_info);
mp_image_data = (unsigned int *)m_my_image.GetBits();
mp_image_data += m_bmp_info.bmWidthBytes / sizeof(unsigned int);
```

> `GetObject((HBITMAP)m_my_image, sizeof(BITMAP), &m_bmp_info);` : 비트맵 정보를 가져온다.

```c
CClientDC dc(this);

unsigned int *p = mp_image_data;
int count = m_bmp_info.bmWidth * m_bmp_info.bmHeight;

for(int i = 0; i < count; i++) {
    // *p = 0xAARRGGBB
    // CImage의 순서는 알파, 레드, 그린, 블루 순
    *p = 0x00FF0000;
    p--;
    // 빨간색을 계속 넣는다.
}

m_my_image.Draw(dc, 0, 0);
```

> 엄청난 속도의 개선을 가져온다.(0ms!!!)

