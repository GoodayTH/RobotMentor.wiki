> Thread가 특정 자원을 공유하며 쓰는 예시

> 기존에 200000개씩 추가로 소수를 구하던 과정을
>
> 1600000개의 소수의 합을 구하는데 32개의 Thread를 생성해서 구해보자.
>
> Thread의 구성은 32개의 Thread를 갖고 
>
> 하나의 Thread는 2, 34, 66 ....
>
> 3, 35, 67 .... 이런식으로 32씩 더하면서 32까지 총 32개의 Thread를 생성하게 된다.
>
> 그런데 Core가 32개가 아닌데 Thread를 32개나 만드는 이유는??
>
> 2의 배수의 소수를 구하는 과정은 금방끝나기에 32개를 만든다 하더라도 절반이상은 금방끝나기때문!

```c
// Dlg.h
struct ThreadData 
{
    HWND h_wnd;
    CListBox* p_list_box;
    HANDLE h_kill_event;
    HANDLE h_thread;
    DWORD thread_id;
    unsigned int start_step, end_step, thread_count;
    __int64* p_sum;
};

private:
    unsigned int m_step = 1600000;
    int m_thread_count = 32;
    __int64 m_sum = 0;              // 모든 Thread가 공유할 자원
    unsigned int m_start_tick;
```

> 시작버튼 클릭 시 32개의 Thread 생성

```c
if(m_thread_list.GetCount() > 0) return;

m_sum = 0;
m_start_tick = GetTickCount();

ThreadData * p;

for(int i = 0; i < m_thread_count; i++) {
    p = new ThreadData;
    p->h_wnd = m_hWnd;
    p->start_step = 2 + i;
    p->end_step = m_step;
    p->p_list_box = &m_data_list;
    p->thread_count = m_thread_count;
    p->p_sum = &m_sum;
    p->h_kill_event = CreateEvent(NULL, 1, 0, NULL);
    p->h_thread = CreateThread(NULL, 0, InsertItemToList, p, 0, &p->thread_id);

    CString str;
    str.Format(L"%08x : (%u ~ %u)까지 합산", p->thread_id, p->start_step, p->end_step);
    m_thread_list.InsertString(i, str);
    m_thread_list.SetItemData(i, p);
}
```

```c
DWORD WINAPI InsertItemToList(void* ap_data)
{
    ThreadData* p_data = (ThreadData*)ap_data;
    CString str;

    int start_tick = GetTickCount(), kill_flag = 0;
    int index;

    unsigned int i ;
    for(i = p_data->start_step; i <= p_data->end_step; i += p_data->thread_count) {
        if(WaitForSingleObject(p_data->h_kill_event, 0) == WAIT_OBJECT_0) {
            kill_flag = 1;
            break;
        }

        if(IsPrime(i)) *p_data->p_sum += i;
    }

    CloseHandle(p_data->h_)
}
```

```c
// On27001
ThreadData * p = (ThreadData *)lParam;
int count = m_thread_list.GetCount();
for(int i = 0; i < count; i++) {
    if(m_thread_list.GetItemDataPtr(i) == p) {
        m_thread_list.DeleteString(i);
        CloseHandle(p->h_kill_event);

        if(wParam == 0) delete p;
        else p->thread = NULL;

        break;
    }

if(count == 1) {
    CString str;
    str.Format(L"2~%u까지 소수의 합은 %lld이다. (%ums)", m_step, m_sum, GetTickCount() - m_start_tick);
    int index = m_data_list.InsertString(-1, str);
    m_data_list.SetCurSel(index);
}
}
```

---

> 그런데 문제는 동시에 m_sum을 쓰게 되는경우???

```c
// Dlg.cpp
CRITICAL_SETCTION gh_sum_lock;

// OnInitDlg
InitializeCriticalSection(&gh_sum_lock);

// OnDestroy
DeleteCriticalSection(&gh_sum_lock);
```

```c
DWORD WINAPI InsertItemToList(void* ap_data)
{
    // ...

    if(IsPrime(i)) {
        EnterCriticalSection(&gh_sum_lock);
        *p_data->p_sum += i;
        LeaveCriticalSection(&gh_sum_lock);
    }

    // ...
```

> CriticalSection을 쓸 때 주의 사항은 TerminateThread와 같은 함수를 쓰면 Enter후 Leave를 하지 않는 문제가 발생하며 데드락에 걸릴 수 있다.

> 여기서 중요한 점은 Critical Section을 거는 시점이다
>
> 만약 아래와 같이 Critical Section을 걸었다고 가정해보자

```c
EnterCriticalSection(&gh_sum_lock);
if(IsPrime(i)) *p_data->p_sum += i;
LeaveCriticalSection(&gh_sum_lock);
```

> 가장 부하가 큰 구간이 IsPrime을 구하는 구간인데 거기에 CriticalSection을???
>
> 정말 성능이 떨어지는 코드가 될 것이다.