* [소스코드]()

---

<img src="mfc_sdi_1_Image.png" width="50%" height="50%">

<img src="mfc_sdi_2_Image.png" width="50%" height="50%">

> 아무런 옵션을 넣지 않는 sdi 화면은 위와 같다.

---

### OnPaint -> OnDraw

<img src="mfc_sdi_3_Image.png" width="50%" height="50%">

> 동작은 동일하다 사각형 하나를 그려보면 아래와 같은 코드를 추가하면 된다.

```c
void CMFCApplication2View::OnDraw(CDC* pDC)
{
	CMFCApplication2Doc* pDoc = GetDocument();
	ASSERT_VALID(pDoc);
	if (!pDoc)
		return;

	// TODO: 여기에 원시 데이터에 대한 그리기 코드를 추가합니다.

	pDC->Rectangle(10, 10, 100, 100);
}
```

---

### OnInitDialog -> OnInitialUpdate

<img src="mfc_sdi_4_Image.png" width="50%" height="50%">

> 클래스 마법사에서  OnInitialUpdate를 추가하면 된다.

```c
void CMFCApplication2View::OnInitialUpdate()
{
	CView::OnInitialUpdate();

	
}
```

---

### sdi를 단순화 해보자.

<img src="mfc_sdi_5_Image.png" width="50%" height="50%">

> View만 쓰고 Doc은 쓰지 않겠다.

<img src="mfc_sdi_6_Image.png" width="50%" height="50%">

<img src="mfc_sdi_7_Image.png" width="50%" height="50%">

```c
void CChildView::OnPaint() 
{
	CPaintDC dc(this); // 그리기를 위한 디바이스 컨텍스트입니다.
	
	// TODO: 여기에 메시지 처리기 코드를 추가합니다.
	
	// 그리기 메시지에 대해서는 CWnd::OnPaint()를 호출하지 마십시오.
	dc.Rectangle(10, 10, 100, 100);
}
```

<img src="mfc_sdi_8_Image.png" width="50%" height="50%">

---

### sdi를 대화상자와 유사하게 변경해보자.

<img src="mfc_sdi_9_Image.png" width="50%" height="50%">

<img src="mfc_sdi_10_Image.png" width="50%" height="50%">

<img src="mfc_sdi_11_Image.png" width="50%" height="50%">

<img src="mfc_sdi_12_Image.png" width="50%" height="50%">