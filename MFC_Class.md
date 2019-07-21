* [참고사이트](https://blog.naver.com/tipsware/221418048092)

---

### CWinApp, CWnd

* CWinApp - Windows 운영체제를 의미
* CWnd - Windows 운영체제 내의 어플리케이션 창(Window)을 의미

* [참고 CWinApp과 CWnd에 관해서](https://blog.naver.com/tipsware/221310182751)

> CWinApp - 응용 프로그램과 관련된 작업(Windows Class 등록, 메인 윈도우 생성, 메시지 처리 등)을 처리하는 클래스 이다. WIN32의 WinMain에 있던 작업을 클래스로 구성한 것이다.
>
> CWnd - MFC의 버튼, 에디트 컨트롤, 리스트 박스 등 모두 Window이고 이 Window를 컨트롤 하는 클래스이다.

---

### CDialogEx

* [참고사이트](https://blog.naver.com/tipsware/221330679787)

> 우선 CDialogEx는 CWnd의 자녀클래스이다.
>
> Window 운영체제는 컨트롤을 좀 더 편하게 구성관리 할 수 있도록 '대화상자'라는 개념을 제공한다.
>
> MFC에서 대화상자를 사용하려면 CDialog(Ex)클래스를 사용하면 된다.

> (참고) CDialog와 CDialogEx의 차이점은 역시 Ex에 기능이 추가 되었고 대화상자의 배경색이나 배경이미지를 출력하는 기능을 기본으로 제공한다.
