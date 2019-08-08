* [소스코드]()

---

### 프로젝트 생성하기

<center><img src="mfc_sdi_2_1_Image.png" width="50%" height="50%"></center>

<img src="mfc_sdi_2_2_Image.png" width="50%" height="50%">

<img src="mfc_sdi_2_3_Image.png" width="50%" height="50%">

<img src="mfc_sdi_2_4_Image.png" width="50%" height="50%">

---

<img src="mfc_sdi_2_5_Image.png" width="50%" height="50%">

> 파일을 열거나 저장할때 모든 파일이 아닌 특정파일만 열고 저장하고 싶다면?

> 리소스뷰 -> 스트링 테이블로 이동

<img src="mfc_sdi_2_6_Image.png" width="50%" height="50%">

> IDR_MAINFRAME을 다음과 같이 수정한다.

```s
MFCApplication6\n\nMFCApplication6\n텍스트 파일(*.txt)\n.txt\nMFCApplication6.Document\nMFCApplication6.Document
```

> `\n\n\n`를
>
> `\n텍스트 파일(*.*)\n.txt\n`로 수정

<img src="mfc_sdi_2_7_Image.png" width="50%" height="50%">

---

> 새로 만들기(Ctrl+N)를 누르면 호출되는 함수 처리

<img src="mfc_sdi_2_8_Image.png" width="50%" height="50%">

```c
BOOL CMFCApplication6Doc::OnNewDocument()
{
	if (!CDocument::OnNewDocument())
		return FALSE;
	if (!m_viewList.IsEmpty())
	{
		reinterpret_cast<CEditView*>(m_viewList.GetHead())->SetWindowText(nullptr);
	}

	// TODO: 여기에 재초기화 코드를 추가합니다.
	// SDI 문서는 이 문서를 다시 사용합니다.

	return TRUE;
}
```

> `m_viewList`가 View를 의미하고 Head정보를 받아와서(`.GetHead()`) 윈도우의 텍스트를 비운다.(`SetWindowText(nullptr)`)

---

> 저장이나 열기 함수 처리

```c
void CMFCApplication6Doc::Serialize(CArchive& ar)
{
	// CEditView에는 모든 serialization을 처리하는 edit 컨트롤이 들어 있습니다.
	if (!m_viewList.IsEmpty())
	{
		reinterpret_cast<CEditView*>(m_viewList.GetHead())->SerializeRaw(ar);
	}
#ifdef SHARED_HANDLERS

	if (m_viewList.IsEmpty() && ar.IsLoading())
	{
		CFile* pFile = ar.GetFile();
		pFile->Seek(0, FILE_BEGIN);
		ULONGLONG nFileSizeBytes = pFile->GetLength();
		ULONGLONG nFileSizeChars = nFileSizeBytes/sizeof(TCHAR);
		LPTSTR lpszText = (LPTSTR)malloc(((size_t)nFileSizeChars + 1) * sizeof(TCHAR));
		if (lpszText != nullptr)
		{
			ar.Read(lpszText, (UINT)nFileSizeBytes);
			lpszText[nFileSizeChars] = '\0';
			m_strThumbnailContent = lpszText;
			m_strSearchContent = lpszText;
		}
	}
#endif
}
```

---

> View 윈도우가 만들어지기 전 호출되는 함수는? (OnInitDialog)

```c
BOOL CMFCApplication6View::PreCreateWindow(CREATESTRUCT& cs)
{
	// TODO: CREATESTRUCT cs를 수정하여 여기에서
	//  Window 클래스 또는 스타일을 수정합니다.

	BOOL bPreCreated = CEditView::PreCreateWindow(cs);
	cs.style &= ~(ES_AUTOHSCROLL|WS_HSCROLL);	// 자동 줄바꿈을 사용합니다.

	return bPreCreated;
}
```

---

> 마우스 우클릭 처리 함수

```c
void CMFCApplication6View::OnRButtonUp(UINT /* nFlags */, CPoint point)
{
	ClientToScreen(&point);
	OnContextMenu(this, point);
}
```