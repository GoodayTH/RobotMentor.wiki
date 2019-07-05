cpp_Thread
===

[cppreference](https://en.cppreference.com/w/cpp/thread)

> 기존에 OS별 별도로 돌던 thead를 하나로 합쳐보자!
> 
> 단, C++표준이기에 모든 OS에서 돌아가게 만들었다. 
>
> 그에 따른 쓰기 불편한 점이 몇 가지 존재한다.. 

---

* 다른 코스에서 쓰레딩 프로그래밍에 대해 배운다.
* 그래서 C++에서 쓰레딩 라이브러리 사용법에 초점을 맞춤
* 특히
    * 쓰레드
    * 뮤텍스
    * 조건 변수
    * 더 있으나, 여기선 배우지 않는다.

---

### C++11 이전의 멀티 쓰레딩

```c
// Windwos
#include <Windows.h>

DWORD WINAPI PrintMessage()
{
    // ...
}

int main() {
    DWORD myThreadID;

    HANDLE myHandle = CreateThread(0, 0, PrintMessage, NULL, 0, &myThreadID);

    WaitForSingleObject(myHandle, INFINITE);
    // thread가 종료될때 까지 기다린다.

    CloseHandle(myHandle);

    return 0;
}
```

```c
// POSIX(pthread)
#include <pthread.h>

void *printMessage()
{
    // ...
}

int main() {
    pthread_t thread = 0;

    int result_code = pthread_create(&thread, NULL, printMessage, NULL);

    result_code = pthread_join(thread, NULL);

    return 0;
}
```

---

### C++11 이전의 멀티쓰레딩

* C++11 전까지 표준 멀티쓰레딩 라이브러리가 없음
* OS마다 멀티쓰레딩 구현이 달랐음
    * 리눅스/유닉스 : POSIX(pthread)
    * 윈도우 쓰레드
    * 윈도우에서 pthread를 사용할순 있음(ver 1003.1만)

---

### 쓰레드 개체 만들기 (thread 생성)

```c
#include <iostream>
#include <string>
#include <thread>

void PrintMessage(const std::string& message)
{
    std::cout << message << std::endl;
}

int main() {
    std::thread thread(PrintMessage, "Message from a child thread");

    PrintMessage("Message from a main thread");

    return 0;
}
```

> 단, 위의 예는 Main이 끝나도 Thread가 계속 돌아가는 위험이 있음

---

### 해결법?

```c
#include <iostream>
#include <string>
#include <thread>

void PrintMessage(const std::string& message)
{
    std::cout << message << std::endl;
}

int main() {
    std::thread thread(PrintMessage, "Message from a child thread");

    PrintMessage("Message from a main thread");

    thread.join();

    return 0;
}
```

### 쓰레드 ID 구하기

```c
#include <iostream>
#include <sstream>
#include <string>
#include <thread>

void PrintMessage(const std::string& message)
{
    std::cout << message << std::endl;
}

int main() {
    std::thread thread(PrintMessage, "Message from a child thread");

    std::thread::id childThreadOD = thread.get_id();
    std::stringstream ss;
    ss << childThreadID;
    std::string childThreadISStr = ss.str();
    
    PrintMessage("Waiting the child thread(ID : " + childThreadIDStr + ")");

    thread.join();

    return 0;
}
```

---

### 쓰레드 떼어 내기

```c
#include <iostream>
#include <string>
#include <thread>

void PrintMessage(const std::string& message)
{
    std::cout << message << std::endl;
}

int main() {
    std::thread thread(PrintMessage, "Message from a child thread");
    
    PrintMessage("Waiting the child thread");

    // 떼어 내기
    thread.detach();

    // 다시 붙이고 싶다면?
    if(thread.joinable())
    {
        thread.join();
    }

    return 0;
}
```

---

### 람다와 쓰레딩

```c
#include <iostream>
#include <string>
#include <thread>


int main() {
    auto PrintMessage = [](const std::string& message)
    {
        std::cout << message << std::endl;
    };

    std::thread thread(PrintMessage, "Message from a child thread");
    
    PrintMessage("Waiting the child thread");

    thread.join();

    return 0;
}
```

---

### 매개변수를 참조로 전달

```c
#include <iostream>
#include <string>
#include <thread>
#include <vector>

int main() {
    std::vector<int> list(100, 1);
    int result = 0;

    std::thread thread([](const std::vector<int>& v, int& result)
    {
        for( auto item : v )
        {
            result += item;
        }
    }, list, std::ref(result));

    thread.join();

    std::cout << "Result: " << result << std::endl;

    return 0;
}
```

---

### 도우미 함수들(this_thread)

* 네임스페이스 그룹
* 현재 쓰레드에 적용되는 도우미 함수들이 있음
    * get_id()
    * sleep_for()
    * sleep_until()
    * yield()

```c
#include <iostream>
#include <chrono>
#include <string>
#include <thread>

void PrintCurrentTime() {/* 현재 시간 출력 */}

void PrintMessage(const std::string& message)
{
    std::cout << "Sleep now ... ";
    PrintCurrentTime();

    std::this_thread::sleep_for(std::chrono::seconds(3));
    // thread 3초 자라

    std::cout << message << " ";
    PrintCurrentTime();
}

int main() {
    std::thread thread(PrintMessage, "Message from a child thread");
    
    PrintMessage("Waiting the child thread");

    thread.join();

    return 0;
}
```

---

### 다른 쓰레드에게 양보하기

```c
auto end = std::chrono::high_resolution_clock::now() + delay;

while(std::chrono::high_resolution_clock_now() < end)
{
    std::this_thread::yield();
}
```

---

### Mutex

> 공유 자원 잠그기

```c
#include <iostream>
#include <mutex>
#include <string>
#include <thread>

void PrintMessage(const std::string& message)
{
    static std::mutex sMutex;
    // 물론 이런식으로 static을 쓰는건 좋지 못한 습관

    sMutex.lock();
    std::cout << message << std::endl;
    sMutex.unlock();
}

int main() {
    std::thread thread(PrintMessage, "Message from a child thread");
    
    PrintMessage("Waiting the child thread");

    thread.join();

    return 0;
}
```

---

### 뮤텍스 흔히 하는 실수??

```c
#include <iostream>
#include <mutex>
#include <string>
#include <thread>

void PrintMessage(const std::string& message)
{
    static std::mutex sMutex;
    // 물론 이런식으로 static을 쓰는건 좋지 못한 습관

    sMutex.lock();
    std::cout << message << std::endl;
    // sMutex.unlock();
    // unlock을 안한경우
}

int main() {
    std::thread thread(PrintMessage, "Message from a child thread");
    
    PrintMessage("Waiting the child thread");

    thread.join();

    return 0;
}
```

#### 해결책 : std::scoped_lock(C++17)

> 기본적으로 unlock을 잘하는게 정답이고..

```c
void PrintMessage(const std::string& message)
{
    static std::mutex sMutex;
    // 물론 이런식으로 static을 쓰는건 좋지 못한 습관

    std::scoped_lock<std::mutex> lock(sMutex);
    std::cout << message << std::endl;
}
```

#### std::scoped_lock(C++17) 사용법 추가

```c
void PrintMessage(const std::string& message)
{
    static std::mutex sMutex;
    // 물론 이런식으로 static을 쓰는건 좋지 못한 습관

    // 다음과 같이 나눌 경우 scoped_lock을 별도로 걸 수 있다.
    {
        std::scoped_lock<std::mutex> lock(sMutex);
        std::cout << message << std::endl;    
    }

    {
        std::scoped_lock<std::mutex> lock(sMutex);
        std::cout << message << std::endl;    
    }
    
}
```

---

### 