> 마우스 왼쪽은 선 색상
>
> 마우스 오른쪽은 채우기 색상으로 변경

> 참고로 ListBox는 왼쪽 마우스에 대한 처리는 담당하나 오른쪽 마우스에 대한 처리는 직접 만들어서 사용해야한다.

```c
class MyColorList : public TH_ListBox
{
public:
    void DrawUserItem(CDC * ap_dc, RECT * ap_rect, int a_index, void * ap_data, unsigned char a_select_flag, unsigned char a_focus_flag)
    {
        COLORREF color = GetItemData(a_index);
        if(color == 0xFFFFFFFF) {
            ap_dc->SetTextColor(RGB(255, 200, 0));
            ap_dc->DrawText(L"[X]", 3, ap_rect, DT_CENTER | DT_VCENTER | DT_SINGLELINE);
        } else {
            CRect r(ap_rect->left + 2, ap_rect->top + 2, ap_rect->right - 2, ap_rect->bottom - 2);
            ap_dc->FillSolidRect(r, color);
        }
    }

    virtual LRESULT WindowProc(UINT message, WPARAM wParam, LPARAM lParam)
    {
        if(message == WM_RBUTTONDOWN) {
            //CPoint pos(LOWWORD(lParam), HIWORD(lParam));
            CPoint pos(GET_X_LPARM(lParam), GET_Y_LPARAM(lParam));
            BOOL outside_flag = TRUE;
            int index = itemFromPoint(pos, outside_flag);
            if(outside_flag == FALSE) {
                SetCurSel(index);
                GetParent()->PostMessage(27001, index);
            }
        }

        return TH_ListBox::WindowProc(message, wParam, lParam);
    }
}
```

> `if(outside_flag == FALSE)` : 리스트 박스 밖을 클릭하면 FALSE로 자동 변환된다.

> 클래스 마법사를 통해서 27001메시지를 추가한다.

```c
// Dlg.h
afx_msg LRESULT Dlg::On27001(WPARAM wParam, LPARAM lParam)
{
    m_brush_color = m_color_list.GetItemData(wParam);
    m_draw_wnd.SetBrushColor(m_brush_color);
    Invalidate(m_brush_rect);
    return 0;
}
```

---

> 그림을 읽고 저장하는 기능을 추가하자

```c
// OnBnClickPngSaveBtn
whar_t name_filter[] = L"모든 파일 (*.*) |*.*|PNG 파일(*.png)|*.png||";
CFileDialog ins_dlg(FALSE, L"png", L"*.png", OFN_HIDEREADONLY | OFN_NOCHANGEDIR | OFN_OVERWRITEPROMPT, name_filter);
ins_dlg.m_ofn.nFilterIndex = 2;
if(IDOK == ins_dlg.DoMoal()) {
    m_draw_wnd.SavePngImage(ins_dlg.GetPathName());
}
```

```c
// DrawWnd
// SavePngImage(const wahr_t * ap_file_path)
m_image.Save(ap_file_path, Gdiplus::ImageFormatPNG);
```

> 파일 저장 다이얼로그 생성

![이미지](mfc_Paint_5_Image_01.png)

```c
// OnBnClickPngLoadBtn
whar_t name_filter[] = L"모든 파일 (*.*) |*.*|PNG 파일(*.png)|*.png||";
CFileDialog ins_dlg(TRUE, L"png", L"*.png", OFN_HIDEREADONLY | OFN_NOCHANGEDIR, name_filter);
ins_dlg.m_ofn.nFilterIndex = 2;
if(IDOK == ins_dlg.DoMoal()) {
    m_draw_wnd.LoadPngImage(ins_dlg.GetPathName());
}
```

```c
// LoadPngImage(const whar_t * ap_file_path)
m_image.Destroy();
m_image.ReleaseDC();
m_image.Destroy();

m_image.Load(ap_file_path);
m_image_dc.Attach(m_image.GetDC());
```

> 여기서 문제가 발생!
>
> 위 처럼 CImage를 Destroy 후 다시 Attach하는 방식으로 구현 시 오류가 발생
>
> CImage가 우리가 사용하는 방법 처럼 DC를 대용해서 이미지를 그리고 하는 용도가 아니라 실체는 이미지만 받아와서 그리는 클래스이기때문
>
> 이제부터는 CDC를 직접 만들어서 구현하도록 변경하겠다

---

```c
// Dlg.h
private:

```

> 우선 기존의 코드를 보자

```c
// OnCreate
// ...
CRect r;
GetClientRect(r);

m_image.Create(r.Width(), r.Height(), 32);
m_temp_image.Create(r.Width(), r.Height(), 32);

m_image_dc.Attach(m_image_GetDC());
m_image_dc.FillSolidRect(r, RGB(255, 255, 255));

m_temp_dc.Attach(m_temp_image.GetDC());
m_temp_dc.SelectObject(&m_my_pen);
m_temp_dc.SelectObject(&m_my_brush);
```

> CImage인 m_image, m_temp_image를 생성 후
> 
> GetDC()를 통해서 dc정보를 CDC인 m_image_dc, m_temp_dc에 넣는 형태

```c
// OnCreate
// ...
CRect r;
GetClientRect(r);

m_image.Create(r.Width(), r.Height(), 32);
m_temp_image.Create(r.Width(), r.Height(), 32);

CClientDC dc(this);
m_image_dc.CreateCompatibleDC(&dc);
::SelectObject(m_image_dc, m_image);
//m_image_dc.Attach(m_image_GetDC());
m_image_dc.FillSolidRect(r, RGB(255, 255, 255));

m_temp_dc.CreateCompatibleDC(&dc);
::SelectObject(m_temp_dc, m_temp_image);
//m_temp_dc.Attach(m_temp_image.GetDC());
m_temp_dc.SelectObject(&m_my_pen);
m_temp_dc.SelectObject(&m_my_brush);
```

```c
// OnDestroy
//m_temp_dc.Detach();
//m_temp_image.ReleaseDC();
m_temp_dc.DeleteDC();

//m_image_dc.Detach();
//m_image.ReleaseDC();
m_image_dc.DeleteDC();

m_my_pen.DeleteObject();
m_my_brush.DeleteObject();
```

```c
// LoadPngImage(const wchar_t * ap_file_path) 
{
    m_image.Destroy();

    m_image.Load(ap_file_path);
    ::SelectObject(m_image_dc, m_image);

    Invalidate();
}
```

```c
// OnPaint
CPaintDC dc(this);

dc.BitBlt(0, 0, m_image.GetWidth(), m_image.GetHeight(), &m_image_dc, 0, 0, SCROCOPY);
// m_image.Draw(dc, 0, 0);
```

> 모든 m_image.Draw를 변경해야함.

![이미지](mfc_Paint_5_Image_02.png)