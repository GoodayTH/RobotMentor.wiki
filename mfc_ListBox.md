### ListBox 기초

> EditBox Text 읽어오기

```c
void CMFCApplication1Dlg::OnBnClickedAddBtn()
{
	CString str;
	GetDlgItemText(IDC_EDIT_BOX, str);
}
```

> ListBox 변수로 지정하기
>
> ListBox 우클릭 -> 변수 추가 -> 이름지정

> 이렇게 사용하는 이유는 ListBox의 경우 기능이 많기에 단순 GetDlgItemText, SetDlgItemText 등을 이용하기에는 부족하기 때문.

```c
void CMFCApplication1Dlg::OnBnClickedAddBtn()
{
	CString str;
	GetDlgItemText(IDC_EDIT_BOX, str);

    m_data_list.AddString(str);
}
```

![이미지](mfc_ListBox_Image_01.PNG)

> 그런데? ListBox에 들어가는 글자는 정렬이되고,
>
> 내가 어디에 추가했는지 알고 싶다면??

```c
void CMFCApplication1Dlg::OnBnClickedAddBtn()
{
	CString str;
	GetDlgItemText(IDC_EDIT_BOX, str);

    int index = m_data_list.AddString(str);
    m_data_list.SetCurSel(index);
}
```

![이미지](mfc_ListBox_Image_02.PNG)

> 추가와 동시에 커서가 뜨게 된다.

> 그렇다면 커서에 따라서 EditBox에 출력을 해보자.

![이미지](mfc_ListBox_Image_03.PNG)

> LBN_SELCHANGE 재 정의

```c
void CMFCApplication1Dlg::OnLbnSelchangeDataList()
{
	int index = m_data_list.GetCurSel();

	if (index != LB_ERR)	// LB_ERR : ListBox Error
	{
		CString str;
		m_data_list.GetText(index, str);

		SetDlgItemText(IDC_EDIT_BOX, str);
	}
}
```

---

### 여기서 부터 심화

> 두 개 이상의 데이터를 관리해보자.

![이미지](mfc_ListBox_Image_04.PNG)

> 이렇게는 하지말자

```c
void CMFCApplication1Dlg::OnBnClickedAddBtn()
{
	CString str, name_str;
	GetDlgItemText(IDC_EDIT_BOX, name_str);

	int age = GetDlgItemInt(IDC_AGE_EDIT);

    str.Format(L"%s, %d", name_str, age);

	int index = m_data_list.AddString(str);
	m_data_list.SetCurSel(index);
}
```

```c
void CMFCApplication1Dlg::OnLbnSelchangeDataList()
{
	int index = m_data_list.GetCurSel();

	if (index != LB_ERR)	// LB_ERR : ListBox Error
	{
		CString str;
        wchar_t temp[32];
        int age;

		m_data_list.GetText(index, str);
        for(int i = 0; i < str.GetLength(); i++) {
            if(str[i] == ',') {
                temp[i] = 0;
                SetDlgItemText(IDC_EDIT_BOX, temp);
                age = _wtoi((const wchar_t *)str + i + 1);
                SetDlgItemInt(IDC_AGE_EDIT, age);
            } else {
                temp[i] = str[i];
            }
        }

		SetDlgItemText(IDC_EDIT_BOX, str);
	}
}
```

> 더 간단한 방법이 있다!

```c
// Dlg.h

struct FriendData
{
    wchar_t name[24];
    int age;
    wchar_t phone[24];
};
```

```c
void CMFCApplication1Dlg::OnBnClickedAddBtn()
{
	CString str, name_str, phone_str;
	GetDlgItemText(IDC_EDIT_BOX, name_str);
    GetDlgItemText(IDC_PHONE_EDIT, phone_str);
	int age = GetDlgItemInt(IDC_AGE_EDIT);

    FriendData *p = new FriendData;
    wcscpy_s(p->name, 24, name_str);
    wcscpy_s(p->phone, 24, phone_str);
    p->age = age;

    str.Format(L"%s(%d)", name_str, age);

	int index = m_data_list.AddString(str);
    m_data_list.SetItemDataPtr(index, p);       // ListBox에는 pointer를 하나 기록할 수 있다.
	m_data_list.SetCurSel(index);
}
```

```c
void CMFCApplication1Dlg::OnLbnSelchangeDataList()
{
	int index = m_data_list.GetCurSel();

	if (index != LB_ERR)	// LB_ERR : ListBox Error
	{
        FriendData *p = (FriendData *)m_data_list.GetItemDataPtr(index);
		
		SetDlgItemText(IDC_EDIT_BOX, p->name);
        SetDlgItemText(IDC_PHONE_EDIT, p->phone);
        SetDlgItemInt(IDC_AGE_EDIT, p->age);
	}
}
```

---

### 더 효율적인 방법은??

```c
void CMFCApplication1Dlg::OnBnClickedAddBtn()
{
	CString str;
    FriendData *p = new FriendData;
	GetDlgItemText(IDC_EDIT_BOX, p->name, 24);
    GetDlgItemText(IDC_PHONE_EDIT, p->phone, 24);
	p->age = GetDlgItemInt(IDC_AGE_EDIT);

    str.Format(L"%s(%d)", p->name, p->age);

	int index = m_data_list.AddString(str);
    m_data_list.SetItemDataPtr(index, p);       // ListBox에는 pointer를 하나 기록할 수 있다.
	m_data_list.SetCurSel(index);
}
```

> 마지막으로 메모리 해제!!

```c
void CMFCApplication1Dlg::OnDestroy()
{
    CDialogEX::OnDestroy();

    int count = m_data_list.GetCount();

    FriendData * p;
    for( int i = 0; i < count; i++ ){
        p = (FriendData*)m_data_list.GetItemDataPtr(i);
        delete p;
    }
    m_data_list.ResetContent();
}
```