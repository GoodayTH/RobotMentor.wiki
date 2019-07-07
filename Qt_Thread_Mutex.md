### Include

```c
#include <QtCore>
#include <QMutex>
```

---

### Example

```c
// Main
#include "mythread.h"

int sharedVar = 10;
QMutex mMutex;

MyThread mThread1(&mMutex, 1, &sharedVar);
MyThread mThread2(&mMutex, 2, &sharedVar);

mThread1.start();   // thread실행
mThread2.start();   // thread실행
```

```c
#ifndef MYTHREAD_H
#define MYTHREAD_H

#include <QtCore>
#include <QMutex>

class MyThread : public QThread
{
public:
    MyThread(QMutex* mu, int myNum, int* sharedNum);
    int myNumber;
    int* num;
private:
    QMutex* mutex
proteced:
    void run();
};
#endif  //MYTHREAD_H
```

```c
#include "mythread.h"

#include <QtCore>
#include <QDebug>
#include <QMutexLocker>

MyThread::MyThread(QMutex* mu, int myNum, int* sharedNum)
{
    mutex = mu;
    myNumber = myNum;
    num = sharedNum;
}

void MyThread::run() 
{
    qDebug() << "Thread " << myNumber << "num: " << num << "*num: " << *num;

    for(int i = 0; i < 5; i++) {
        mutex->lock();
        (*num) = myNumber;
        usleep(10);
        if(*num!=myNumber){
            qDebug() << "! collision ! at Thread" << myNumber;
        }
        qDebug() << i << "After Change, My number: " << myNumber << "*num" << *num;
        mutex->unlock();
        usleep(1);
    }
}
```

---

### 참고사이트

* [참고사이트](https://yunyoungmok.tistory.com/m/entry/%EB%A9%80%ED%8B%B0-%EC%8A%A4%EB%A0%88%EB%93%9C%EC%97%90%EC%84%9C-%ED%95%9C%EA%B0%9C%EC%9D%98-%EB%B3%80%EC%88%98%EB%A5%BC-%EA%B0%99%EC%9D%B4-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0-QT-QMutex)<br>
* [참고사이트](http://youngmok.com/using-shared-variable-in-qt-multi-thread-with-qmutex/)