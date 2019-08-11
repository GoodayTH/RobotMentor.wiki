* [소스코드](https://github.com/GoodayTH/MFC_Calculator_2)

---

<img src="mfc_calculator_2_1.png" width="50%" height="50%">

> 기능추가

---

```c
// Dlg.h
private:
	CCheckListBox m_item_list;
    CListBox m_count_list;
    	CRect m_spin_rect;
	CSpinButtonCtrl m_count_spin;
public:
	afx_msg void OnEnChangeTotalPriceEdit();
	afx_msg void OnLbnSelchangeItemList();
	void CalcTotalPrice();
	void ChangeText(CListBox * ap_list_box, int a_index, const wchar_t *ap_string);
	afx_msg void OnDeltaposCountSpin(NMHDR *pNMHDR, LRESULT *pResult);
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
		L"아메리카노		1900원"	, L"카페라떼			2500원",
		L"카페모카			2800원", L"카라멜마끼아또			3200원",
		L"에스프레소			1800원",L"바닐라라떼			3500원",
		L"카푸치노			3300원",L"비엔나			3500원"
	};
	int price[8] = {1900, 2500, 2800, 3200, 1800, 3500, 3300, 3500};
	m_item_list.SubclassDlgItem(IDC_ITEM_LIST, this);
	m_item_list.SetItemHeight(0, 24);
	m_count_list.SetItemHeight(0, 24);
	
	for (int i = 0; i < MAX_ITEM_COUNT; i++) {
		m_item_list.InsertString(i, p_item_name[i]);
		m_item_list.SetItemData(i, price[i]);
		m_count_list.InsertString(i, L"0");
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
	CString str;
	m_count_list.GetText(index, str);
	int item_count = _wtoi(str);
	
	if (m_item_list.GetCheck(index)) {
		if (item_count == 0) {
			ChangeText(&m_count_list, index, L"1");
		}
	}
	else {
		if (item_count != 0) {
			ChangeText(&m_count_list, index, L"0");
		}
	}
	
	m_count_list.SetCurSel(index);
	m_count_spin.SetWindowPos(NULL, m_spin_rect.left, m_spin_rect.top + index * 24, 0, 0, SWP_NOSIZE);;

	CalcTotalPrice();
}
```

```c
void CMFCApplication1Dlg::ChangeText(CListBox * ap_list_box, int a_index, const wchar_t *ap_string)
{
	ap_list_box->DeleteString(a_index);
	ap_list_box->InsertString(a_index, ap_string);
	ap_list_box->SetCurSel(a_index);
}
```

```c
void CMFCApplication1Dlg::CalcTotalPrice()
{
	int count = m_item_list.GetCount();
	int total_price = 0;
	CString str;

	for (int i = 0; i < count; i++) {
		if (m_item_list.GetCheck(i)) {
			m_count_list.GetText(i, str);
			int item_count = _wtoi(str);
			total_price += m_item_list.GetItemData(i) * item_count;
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

	int index = m_count_list.GetCurSel();
	if (LB_ERR != index && m_item_list.GetCheck(index)) {
		CString str;
		m_count_list.GetText(index, str);
		int item_count = _wtoi(str);

		if (pNMUpDown->iDelta < 0) {
			// 오른쪽 클릭
			if (item_count < 100)item_count++;
		}
		else {
			// 왼쪽 클릭
			if(item_count>1) item_count--;
		}
		str.Format(L"%d", item_count);
		ChangeText(&m_count_list, index, str);

		CalcTotalPrice();
	}
}
```