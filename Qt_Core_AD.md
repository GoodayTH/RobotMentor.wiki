### 1. Threads

* [1) Exploring the current thread](Qt_Core_AD_1)
* [2) Creating threads](Qt_Core_AD_2)
* [3) Inheriting QThread](Qt_Core_AD_3)
* [4) Thread lifecycle](Qt_Core_AD_4)
* [5) QThreadPool](Qt_Core_AD_5)
* [6, 7) QMutex, QMutexLocker](Qt_Core_AD_6)
* [8) QSemaphore](Qt_Core_AD_8)
* [9) QWaitCondition](Qt_Core_AD_9)
* [10) Signals and slots in thread](Qt_Core_AD_10)
* [11) Intro to QtConcurrent](Qt_Core_AD_11)
* [12) QtConcurrent::run](Qt_Core_AD_12)
* [13) QtConcurrent issues](Qt_Core_AD_13)
* [14) QFutureWatcher](Qt_Core_AD_14)
* [15) QFuture getting values](Qt_Core_AD_15)
* [16) QFutureWatcher slots](Qt_Core_AD_16) : 미정리

> 아래 내용은 미정리...
>
> 필요에 따라 강의를 다시 듣는 것을 추천.

---

### 5. Unit Testing

* [5-1) Qt Test](Qt_Core_AD_5_1) : `QTest::qExec` 사용 = `private slots`으로 선언된 매개변수가 없는 함수 테스팅
* [5-2) Basic tests](Qt_Core_AD_5_2) : `QTest::qExec`내에서 함수가 호출되는 순서를 보여준다.
* [5-3) Testing failure](Qt_Core_AD_5_3) : `QFAIL`, `QWARN`, `QCOMPARE` 사용하기
* [5-4) Data driven tests](Qt_Core_AD_5_4) : Data를 Setting후 Test를 진행하는 방법(단 VS에서는 동작하지 않음...)
* [5-5) Benchmarking](Qt_Core_AD_5_5) : QBENCH 사용
* [5-6) Skipping tests and expecint failure](Qt_Core_AD_5_6)

---

### 6. Deploying Qt applications

* [6-1) Intro to deployment](Qt_Core_AD_6_1)
* [6-4) Deploy on Windows](Qt_Core_AD_6_4) : 필요한 dll파일 찾는방법
* [6-5) Static builds](Qt_Core_AD_6_5) : 하나의 exe파일로 만들어보자