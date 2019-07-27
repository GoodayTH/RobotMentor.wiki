* [소스코드](https://github.com/GoodayTH/MFC_Data_Manager_Class)

---

* 코드의 중간 삽입/삭제가 없는 경우 : CPtrArray
* 코드의 중간 삽입/삭제가 많은 경우 : CPtrList

```c
// Dlg.h
//CPtrArray m_pos_list;
CPtrList m_pos_list;
```

> 좌클릭 시 네모 추가

```c
void CMFCApplication3Dlg::OnLButtonDown(UINT nFlags, CPoint point)
{
	POINT * p = new POINT;
	p->x = point.x;
	p->y = point.y;

	// CPtrList 방식
	m_pos_list.AddTail(p);

	// CPtrArray 방식
	// m_pos_list.Add(p);

	CClientDC dc(this);
	dc.Rectangle(point.x - 10, point.y - 10, point.x + 10, point.y + 10);

	CDialogEx::OnLButtonDown(nFlags, point);
}
```

> 우 클릭 시 네모 제거

```c
void CMFCApplication3Dlg::OnRButtonDown(UINT nFlags, CPoint point)
{
	/* // CPtrArray 방식
	POINT* p;
	int count = m_pos_list.GetCount();
	CRect r;

	for (int i = 0; i < count; i++) {
		p = (POINT*)m_pos_list.GetAt(i);
		if (p != NULL) {
			r.SetRect(p->x - 10, p->y - 10, p->x + 10, p->y + 10);
			if (r.PtInRect(point)) {
				// 내부에 있음
				delete p;
				m_pos_list.SetAt(i, NULL);
				// delete를 해도 뒤에 주소가 앞으로 당겨지지 않기에 NULL을 넣어줘야함!
				Invalidate();
				break;
			}
		}
	}
	*/

	// CPtrList 방식
	POINT * p;
	POSITION pos = m_pos_list.GetHeadPosition(), check_pos;
	CRect r;
	while (pos != NULL) {
		check_pos = pos;
		p = (POINT*)m_pos_list.GetNext(pos);
		if (p != NULL) {
			r.SetRect(p->x - 10, p->y - 10, p->x + 10, p->y + 10);
			if (r.PtInRect(point)) {
				delete p;
				m_pos_list.RemoveAt(check_pos);
				Invalidate();
				break;
			}
		}
	}

	CDialogEx::OnRButtonDown(nFlags, point);
}
```

```c
void CMFCApplication3Dlg::OnPaint()
{
	CPaintDC dc(this); // 그리기를 위한 디바이스 컨텍스트입니다.

	if (IsIconic())
	{
        // ...
	}
	else
	{
		/* // CPtrArray 방식
		POINT * p;
		int count = m_pos_list.GetCount();

		for (int i = 0; i < count; i++) {
			p = (POINT*)m_pos_list.GetAt(i);
			if (p != NULL) {
				dc.Rectangle(p->x - 10, p->y - 10, p->x + 10, p->y + 10);
			}
		}
		*/

		// CPtrList  방식
		POINT * p;
		POSITION pos = m_pos_list.GetHeadPosition();
		while (pos != NULL) {
			p = (POINT*)m_pos_list.GetNext(pos);
			dc.Rectangle(p->x - 10, p->y - 10, p->x + 10, p->y + 10);
		}
		// CDialogEx::OnPaint();
	}
}
```

```c
void CMFCApplication3Dlg::OnDestroy()
{
	CDialogEx::OnDestroy();

	/*  // CPtrArray 방식
	POINT * p;
	int count = m_pos_list.GetCount();
	for (int i = 0; i < count; i++) {
		p = (POINT*)m_pos_list.GetAt(i);
		if(p!=NULL) delete p;
	}
	*/

	// CPtrList 방식
	POINT * p;
	POSITION pos = m_pos_list.GetHeadPosition();
	while (pos != NULL) {
		p = (POINT*)m_pos_list.GetNext(pos);
		delete p;
	}
}
```