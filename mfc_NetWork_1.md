### Server 만들기

> 새 프로젝트 -> MFC 응용 프로그램 -> 대화상자 -> Windows 소켓 추가

> 클래스 마법사 -> MFC 클래스 -> CSocket을 상속 받아서 MyServer Class 생성

```c
// Dlg.h
#include "MyServer.h"

// ...

private:
    MyServer m_server;
```

```c
// OnInitDlg
m_server.Create(26001);
```

> Create에서 IP는 지정해주지 않아도 기본 PC의 IP로 지정, 하지만 Port번호는 직접 지정해줘야한다.

---

### Client 만들기

> 새 프로젝트 -> MFC 응용 프로그램 -> 대화상자 -> Windows 소켓 추가

> 버튼을 클릭하면 EditBox의 텍스트를 읽어와서 서버로 보내는 형태로 만들예정

```c
// 버튼 클릭
int value = GetDlgItemInt(IDC_VALUE_EDIT);

CSocket temp;
temp.Create();      // Client 는 Create할 때 IP/Port를 적지 않아도 된다.
temp.Connect(L"192.168.0.118", 26001);

temp.Send(&value, sizeof(int);)
```

---

### Server Listen 만들기

```c
// OnInitDlg
m_server.Create(26001);
m_server.Listen();
```

> 클래스 마법사 -> 가상 함수 -> OnAccept 생성

> MyServer 클래스에서 -> 클래스 마법사 -> MFC 클래스 추가 -> CSocket을 상속하는 클래스 생성(MyUser)

```c
// MyServer.h
#include "MyUser.h"

// ...

private:
    MyUser m_user;
```

```c
// MyServer::OnAccept
Accept(m_user);

CSocket::OnAccept(nErrorCode);
```

> MyUser 클래스 마법사 -> 가상 함수 -> OnReceive 생성

```c
// MyUser::OnReceive
int value;
Receive(&value, sizeof(int));

AfxGetMainWnd()->SetDlgItemInt(IDC_VALUE_EDIT, value);

CSocket::OnReceive(nErrorCode);
```

> MyUser 클래스 마법사 -> 가상 함수 -> OnClose 생성

```c
// MyUser::OnClose
ShutDown(2); // 데이터가 송수신 중이라도 무시하겠다.
Close();
// Client가 접속을 해제 했는 것에 대한 처리
```

---

### 기능을 추가해보자.

> 서버쪽에서 데이터를 잘 수신한 경우 1을 클라이언트로 전송

```c
// MyUser::OnReceive
int value;
Receive(&value, sizeof(int));
AfxGetMainWnd()->SetDlgItemInt(IDC_VALUE_EDIT, value);

value = 1;
Send(&value, sizeof(int));

CSocket::OnReceive(nErrorCode);
```

> 클라이언트쪽도 CSocket을 상속해서 클래스를 만들어야함.

```c
// MyClient : public CSocket
// OnReceive
int value;
Receive(&value, sizeof(int));

AfxGetMainWnd()->SetDlgItemInt(IDC_VALUE_EDIT, value);
```