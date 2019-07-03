RAII(Resource Acquisition is Initialization)
===

RAII 정의 : 자원을 안전하게 쓰기 위해서 해당 스코프를 벗어나면 자원을 해제해주는 기법이다.

---

### Simple Example

> ```c
> // Example
> void Func() {
>       ClassB * B = new ClassB();
>       // do something.
>       delete B;
> }
> // 위 코드는 좋지 못한 코드
>
>
> void Func() {
>       ClassB B;
> }
> ```

---

우선 아래 코드를 보고 문제를 예측해보자.

```c

#include <pthread.h> 

pthread_mutex_t  mutex = PTHREAD_MUTEX_INITIALIZER;

void* do_loop(void *data)
{
    pthread_mutex_lock(&mutex);

    // Do anything.

    pthread_mutex_unlock(&mutex);
}

```

느낌이 오겠지만 코드의 Do anything에서 코드가 죽을 시 데드락이 박생하게된다.

해결책은??

```c

pthread_mutex_t  mutex = PTHREAD_MUTEX_INITIALIZER;

class Lock {
private:
    pthread_mutex_t  m_mutex = PTHREAD_MUTEX_INITIALIZER;
public:
    explicit Lock(pthread_mutex_t mutex) {pthread_mutex_lock(&mutex); m_mutex = mutex;};
    ~Lock() {pthread_mutex_unlock(&mutex);};
}

void * do_loop(void* data)
{
    Lock mylock(&mutex);
    // Do anything
    // 해당 함수가 끝나면 자동으로 소멸자 호출됨.
}

```

---

## RAII의 다른 Example1

```c

int function_A() {
    std::tr1::shared_ptr<dog> pd(new dog());

    // dog pd = new dog();
    // 일 경우 dog 할당된 dog는 해당함수에서 적절하게 지워주지 않는다면 메모리 릭이 발생한다.

    // 해결책 -> shared_ptr
    // 스마트 포인터의 장점을 살리는 방법.
    // 해당 오브젝트 종료 시 자동으로 메모리 반환
}

```

---

## RAII의 다른 Example2

```c

class dog;
class Trick;

void train(tr1::shared_ptr<dog> pd, Trick dogtrick);
Trick getTrick();

int main() {
    tr1::shared_ptr<dog> pd(new dog());
    train(pd, getTrick());
}

```

---

[스마트포인터](Cpp/Smart_Ptr)<br>
[explicit](Cpp/explicit)<br>
[참고사이트](https://blog.seulgi.kim/2014/01/raii.html)<br>
[유투브](https://www.youtube.com/watch?v=ojOUIg13g3I&t=0s&index=11&list=PLE28375D4AC946CC3)<br>