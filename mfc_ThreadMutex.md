> Multithread사용방법은 두 가지가 존재
>
> 1. [Worker thread](#Workerthread)
> 2. [User Interface thread](#Userthread)

---

### Workerthread

> Workerthread란 결국 `AfxBeginThread`를 이용한다.

---

### 사용

```c
CWinThread *pThread = ::AfxBeginThread(ThreadFunc, &pParams);
// ThreadFunc : 스레드가 돌아갈 함수
// pParams : ThreadFunc의 매개변수
```

---

### AfxBeginThread의 생성자

```c
CWinThread* ::AfxBeginThread(
       AFX_THREADPROC pfnThreadProc,
       LPVOID pParam,
       int nPriority = THREAD_PRIORITY_NORMAL, // 기본적으로 주 Process와 동일
       UINT nStackSize = 0,
       DWORD dwCreateFlags = 0,                      // 0 또는 CREATE_SUSPENDED
       LPSECURITY_ATTRIBUTES lpSecurityAttrs = NULL
);
```

---

### Thread 함수 선언

```c
// static이 선언되어 있어야함을 기억
static UINT ThreadFunc(LPVOID pParam)
{
       int option = (int)pParam;
       …
}
```

---

### Thread 매개변수 선언

```c
// 만약 인자가 많은 경우에는
 
typedef struct tagPARAMS
{
       ...
} PARAMS;
 
// 와 같이 한 후에
 
PARAMS *pParams = new PARAMS;
CWinThread *pThread = ::AfxBeginThread(ThreadFunc, &pParams);
```

```c
static UINT ThreadFunc(LPVOID pParam)
{
       PARAMS *pThreadParams = (PARAMS *)pParam;
       ...
       delete pThreadParams;
 
       return 0;
}
```

---

### Thread 일시 중지하고 싶은 경우

```c
//Thread를 잠시 중지시키고 싶을 때는 주 Process에서
pThread->SuspendThread();
 
//다시 돌리고 싶을 때는 주 Process에서
pThread->ResumeThread();
```

---

### Thread 중지 시키기

```c
UINT ThreadPrintNum(LPVOID pParam)
{
       BOOL *pbContinue = (BOOL *)pParam;
       while ( *pbContinue )
       {
             …
       }
       return 0;
}
// 외부에서 pbContinue를 false시킨다.
```

### Thread가 완전히 죽었는지 확인

```c
DWORD result;
result = ::WaitForSingleObject(pThread->m_hThread, 1000);   // 1초기다림
if ( result == WAIT_OBJECT_0 )
{
       // 이곳은쓰레드가확실히종료된상태임
}
else if ( result == WAIT_TIMEOUT )
{
       // 1초가지나도쓰레드가종료되지않은상태
}
```

---

### Userthread

```c
class CUIThread : public CWinThread
{
       DECLARE_DYNCREATE(CUIThread)
public:
       virtual BOOL InitInstance();
};
```

```c
IMPLEMENT_DYNCREATE(CUIThread, CWinThread)
 
BOOL CUIThread::InitInstance()
{
       m_pMainWnd = new CMyDialog;
       m_pMainWnd->ShowWindow(SW_SHOW);
       m_pMainWnd->UpdateWindow();
       return TRUE;
}
```

```
CWinThread *pThread = ::AfxBeginThread(RUNTIME_CLASS(CUIThread));
```

```c
CMyDialog::CMyDialog(CWnd* pParent /*=NULL*/)
       : CDialog(CMyDialog::IDD, pParent)
{
       Create(IDD_MYDIALOG, NULL);
}
```

> 이제 완전히 별도로 동작하는(Thread로 동작하는) 윈도우를 하나 가지는 것이다. 

---

### 참고사이트

* [참고사이트](http://www.sosori.com/2010/03/mfc%EC%97%90%EC%84%9C%EC%9D%98-%EB%A9%80%ED%8B%B0%EC%93%B0%EB%A0%88%EB%93%9Cmultithread.html?m=1)<br>