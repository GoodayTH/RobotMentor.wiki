* [소스코드](https://github.com/GoodayTH/MFC_Calculator_3)

---

<img src="mfc_calculator_3_1.png" width="50%" height="50%">

---

<img src="mfc_calculator_3_2.png" width="50%" height="50%">

> 클래스 마법사 -> MFC 클래스 추가 -> CCheckListBox의 MyListBox추가

---

```c
// Dlg.h
//CCheckListBox m_item_list;
MyListBox m_item_list;
//CListBox m_count_list;
void CalcTotalPrice();
//void ChangeText(CListBox * ap_list_box, int a_index, const wchar_t *ap_string);
CRect m_spin_rect;
CSpinButtonCtrl m_count_spin;
CFont m_my_font;
```

```c
BOOL CMFCApplication1Dlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	// 이 대화 상자의 아이콘을 설정합니다.  응용 프로그램의 주 창이 대화 상자가 아닐 경우에는
	//  프레임워크가 이 작업을 자동으로 수행합니다.
	SetIcon(m_hIcon, TRUE);			// 큰 아이콘을 설정합니다.
	SetIcon(m_hIcon, FALSE);		// 작은 아이콘을 설정합니다.

	// TODO: 여기에 추가 초기화 작업을 추가합니다.

	wchar_t * p_item_name[MAX_ITEM_COUNT] = {
		L"아메리카노    1900원",
		L"카페라떼      2500원",
		L"카페모카      2800원",
		L"카라멜마끼아또3200원",
		L"에스프레소    1800원",
		L"바닐라라떼    3500원",
		L"카푸치노      3300원",
		L"비엔나        3500원"
	};
	int price[8] = {1900, 2500, 2800, 3200, 1800, 3500, 3300, 3500};
	m_item_list.SubclassDlgItem(IDC_ITEM_LIST, this);

	m_my_font.CreatePointFont(96, L"굴림체");
	m_item_list.SetFont(&m_my_font);
	// SetItemHeight 보다 먼저 선언이 되어야 한다.

	m_item_list.SetItemHeight(0, 24);
	//m_count_list.SetItemHeight(0, 24);

	ItemInfo* p;
	
	for (int i = 0; i < MAX_ITEM_COUNT; i++) {
		m_item_list.InsertString(i, p_item_name[i]);
		p = new ItemInfo;
		p->price = price[i];
		p->count = 0;
		m_item_list.SetItemDataPtr(i, p);
		//m_count_list.InsertString(i, L"0");
	}

	m_count_spin.GetWindowRect(m_spin_rect);
	ScreenToClient(&m_spin_rect);

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication1Dlg::OnLbnSelchangeItemList()
{
	int index = m_item_list.GetCurSel();
	ItemInfo* p = (ItemInfo*)m_item_list.GetItemDataPtr(index);
	if (m_item_list.GetCheck(index)) {
		if (p->count == 0) {
			p->count = 1;
		}
	}
	else {
		if (p->count != 0) {
			p->count = 0;
		}
	}
	m_item_list.SetCurSel(index);// 항목을 새로 그리기 위해서
	m_count_spin.SetWindowPos(NULL, m_spin_rect.left, m_spin_rect.top + index * 24, 0, 0, SWP_NOSIZE);;

	CalcTotalPrice();
}
```

```c
void CMFCApplication1Dlg::CalcTotalPrice()
{
	int count = m_item_list.GetCount();
	int total_price = 0;
	ItemInfo* p;

	for (int i = 0; i < count; i++) {
		if (m_item_list.GetCheck(i)) {
			p = (ItemInfo*)m_item_list.GetItemDataPtr(i);
			total_price += p->price * p->count;
		}
	}

	SetDlgItemInt(IDC_TOTAL_PRICE_EDIT, total_price);
}
```

```c
void CMFCApplication1Dlg::OnDeltaposCountSpin(NMHDR *pNMHDR, LRESULT *pResult)
{
	LPNMUPDOWN pNMUpDown = reinterpret_cast<LPNMUPDOWN>(pNMHDR);

	*pResult = 0;

	int index = m_item_list.GetCurSel();
	if (LB_ERR != index && m_item_list.GetCheck(index)) {
		ItemInfo* p = (ItemInfo*)m_item_list.GetItemDataPtr(index);

		if (pNMUpDown->iDelta < 0) {
			// 오른쪽 클릭
			if (p->count < 100)p->count++;
		}
		else {
			// 왼쪽 클릭
			if(p->count > 1) p->count--;
		}
		m_item_list.SetCurSel(index);
		CalcTotalPrice();
	}
}
```

```c
void CMFCApplication1Dlg::OnDestroy()
{
	CDialogEx::OnDestroy();

	int count = m_item_list.GetCount();
	ItemInfo* p;
	for (int i = 0; i < count; i++) {
		p = (ItemInfo*)m_item_list.GetItemDataPtr(i);
		delete p;
	}

	m_item_list.ResetContent();
}
```

```c
class MyListBox : public CCheckListBox
{
	DECLARE_DYNAMIC(MyListBox)

public:
	MyListBox();
	virtual ~MyListBox();

protected:
	DECLARE_MESSAGE_MAP()
public:
	virtual void DrawItem(LPDRAWITEMSTRUCT /*lpDrawItemStruct*/);
	afx_msg void OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags);
};
```

```c
void MyListBox::DrawItem(LPDRAWITEMSTRUCT lpds)
{
	CCheckListBox::DrawItem(lpds);
	// 그리고 싶은 내용
	CDC * p_dc = CDC::FromHandle(lpds->hDC);

	CString str;
	//ItemInfo * p = (ItemInfo*)GetItemDataPtr(lpds->itemID);
	ItemInfo * p = (ItemInfo*)lpds->itemData;
	
	if (p->count > 1) {
		str.Format(L"%d개(%d)", p->count, p->price);
	}
	else {
		str.Format(L"%d개", p->count);
	}
	
	p_dc->SetBkMode(TRANSPARENT);
	if(lpds->itemState & ODS_SELECTED)p_dc->SetTextColor(RGB(255, 255, 0));
	
	p_dc->DrawText(str, &lpds->rcItem, DT_RIGHT|DT_VCENTER|DT_SINGLELINE);

}
```

```c
void MyListBox::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
{

	CCheckListBox::OnKeyDown(nChar, nRepCnt, nFlags);
	GetParent()->SendMessage(WM_COMMAND,MAKEWPARAM(GetDlgCtrlID(), LBN_SELCHANGE) , (LPARAM)m_hWnd);
}

```

```c
// stdafx.h
struct ItemInfo {
	int price;
	int count;
};


```