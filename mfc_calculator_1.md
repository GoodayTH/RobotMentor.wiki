* [소스코드](https://github.com/GoodayTH/MFC_Calculator_1)

---

<img src="mfc_calculator_1_1.png" width="50%" height="50%">

>

---

> ListBox를 기반으로 CheckListBox를 생성해서 쓴다.
>
> 따라서 ListBox를 생성 후 OwnerDraw를 Fixed로 둔다.

<img src="mfc_calculator_1_2.png" width="50%" height="50%">

> 리스트박스 우클릭 -> 이벤트 처리기 마법사 시작 -> LBN_CHANGE 추가

<img src="mfc_calculator_1_3.png" width="50%" height="50%">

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
	
	for (int i = 0; i < MAX_ITEM_COUNT; i++) {
		m_item_list.InsertString(i, p_item_name[i]);
		m_item_list.SetItemData(i, price[i]);
	}

	return TRUE;  // 포커스를 컨트롤에 설정하지 않으면 TRUE를 반환합니다.
}
```

```c
void CMFCApplication1Dlg::OnLbnSelchangeItemList()
{
	int count = m_item_list.GetCount();
	int total_price = 0;

	for (int i = 0; i < count; i++) {
		if (m_item_list.GetCheck(i)) {
			total_price += m_item_list.GetItemData(i);
		}
	}

	SetDlgItemInt(IDC_TOTAL_PRICE_EDIT, total_price);
}
```