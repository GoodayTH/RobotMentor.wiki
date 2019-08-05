* [소스코드](https://github.com/GoodayTH/MFC_ComboBox_Multi)

---

<center><img src="mfc_ComboBox_multi_Image_01.png" width="50%" height="50%"></center>

> 값 나열하기 버튼을 누르면, 에디트 박스 및 콤보박스에 나열된 글자를 모두 나열해준다.

<center><img src="mfc_ComboBox_multi_Image_02.png" width="50%" height="50%"></center>

> 콤보박스 속성 설정

```c
void CMFCApplication8Dlg::OnBnClickedShowBtn()
{
	int num[11];

	// 이런식으로 하면 너무 노가다
	// num[0] = GetDlgItemInt(IDC_EDIT1);

	int i, index;
	CString str, total_str;

	for (i = 0; i < 5; i++) num[i] = GetDlgItemInt(IDC_EDIT1 + i);
	// 이렇게 하면 쉽게 끝난다.
	// for (i = 0; i < 11; i++) num[i] = GetDlgItemInt(IDC_EDIT1 + i);
	
	// 정석적 방법은 이렇게(알아보기 쉽게)
	CComboBox * p_combo;
	for (i = 0; i < 6; i++) {
		p_combo = (CComboBox*)GetDlgItem(IDC_COMBO1 + i);
		index = p_combo->GetCurSel();
		if (index != CB_ERR) {
			p_combo->GetLBText(index, str);
			num[5 + i] = _wtoi(str);
		}
		else {
			// 선택을 하지 않으면 0
			num[5 + i] = 0;
		}
	}

	for (i = 0; i < 11; i++) {
		str.Format(L"%d, ", num[i]);
		total_str = total_str + str;
	}

	SetDlgItemText(IDC_NUM_EDIT, total_str);
}
```