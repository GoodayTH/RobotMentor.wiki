### 설치가이드

* [Qt with Visual Studio 2017](Qt_VS_2017)
* [Qt Creator KMS(키보드설정) Import 시키기](Qt_KMS)

---

### Qt 이해하기

* [Hellow World](Qt_Hellow_World)
* [Qt-1 : 빈프로젝트로 개념잡기](Qt_1) : QCoreApplication
* [Qt-2 : 최소한의 Widget App 만들기](Qt_2) : QApplication, QPushButton
* [Qt-3 : Signal and Slot](Qt_3) : pushbotton signal and slot 처리
* [Qt-4 : Signal and Slot2](Qt_4)
* [Qt-5 : Widgets Subclassing](Qt_5)
* [Qt-6 : Signal 직접정의하기](Qt_6)
* [Qt-7 : 위젯 라이프 사이클](Qt_7) : qDebug() 사용하기, 위젯 라이프 사이클 확인하기
* [Qt-8 :  .ui파일로 form 만들기](Qt_8)

#### Demo Project만들기 1

> Qt를 이용하여 CMake파일을 쉽게 만들어주는 CMakeWizard를 만들어보자.
>
> [전체 소스코드 GitHub](https://github.com/GoodayTH/CMakeWidzard2)

* [Qt-9 : 프로젝트 설명](Qt_9)
* [Qt-10 : 프로젝트 생성 및 기본 UI만들기](Qt_10)
* [Qt-11 : Layout활용한 위젯 배치](Qt_11) : QtDesiner에서 Layout이용하기
* [Qt-12 : QAction 사용하기](Qt_12) : 메뉴바에 액션 추가하는 방법
* [Qt-13 : QAction을 통해서 QTableWidget 다루기](Qt_13) : Signal and Slot 기능을 이용하여 QTableWidget 아이템 추가 제거하기
* [Qt-14 : QListWidget 아이템 추가](Qt_14)
* [Qt-15 : QListWidget에 Signal and Slot 추가](Qt_15)
* [Qt-16 : Widget 값 읽어오기](Qt_16)
* [Qt-17 : QTextStream으로 문자열 생성](Qt_17)
* [Qt-18 : QFile로 결과 파일 생성하기](Qt_18)

#### Qt with boost Lib

> asio, filesystem, log, system 등을 중점적으로 본다.

* [Qt-19 : Boost 윈도우 설치](Qt_19)

> 데모프로젝트 asio(비동기io)를 활용한 Qt RestClient 프로젝트
> 
> * [VS Git](https://github.com/GoodayTH/QtBoostLibExample_VS)
> * [Qt Creator Git](https://github.com/GoodayTH/QtBoostLibExample_QTC)

* [Qt-20 : 기본 UI 구성](Qt_20)
* [Qt-21 : boost 링크와 io_service 생성](Qt_21) : 내용없음
* [Qt-22 : asio bind, resolver를 이용한 DNS to IP](Qt_22)
* [Qt-23 : asio connect로 연결하기](Qt_23)
* [Qt-24 : async read로 데이터 받아오기](Qt_24)
* [Qt-25 : async read활용 나머지 데이터 읽기](Qt_25)
* [Qt-26 : signal/slot 추가하여 결과 출력하기](Qt_26)

---

### Qt Core Intermediate with C++ 정리

#### 01. Memory Management

* [1) Parent Child Relationships](Qt_IM_1) : `QCoreApplication a(argc, argv);`는 자녀클래스의 소멸자까지 호출해주지 않는다.

#### Qt Smart Pointer

* [2) QPointer](Qt_IM_2)
* [3) QScopedPointer](Qt_IM_3)
* [4) QSharedPointer](Qt_IM_4)

#### Qt Container

* [5) QListvsQVector](Qt_IM_5)
* [6) QHash](Qt_IM_6)
* [7) QSet](Qt_IM_7)
* [8) QMap](Qt_IM_8)
* [9) QLinkedList](Qt_IM_9)

#### QSettings : 시스템 변수 등록

* [10) Introduction with QSettings](Qt_IM_10)
* [11) Groups in QSettings](Qt_IM_11)
* [12) Navigating groups](Qt_IM_12)

#### Working with the file system

> [QIODevice class](https://doc.qt.io/qt-5/qiodevice.html) 관련된 내용!

* [13) QBuffer](Qt_IM_13)
* [14) QDir](Qt_IM_14)
* [15) QFileInfo](Qt_IM_15)
* [16) QStorageInfo](Qt_IM_16)
* [17) QFile](Qt_IM_17)
* [18) Reading Files](Qt_IM_18)
* [19) QDataStream](Qt_IM_19)
* [20) QTextStream](Qt_IM_20)
* [21) QLockFile](Qt_IM_21) : 하나의 파일에 동시에 접근하여 Deadlock을 방지하기 위한 방법

#### Exploring QDebug

* [22) Installing a message handler](Qt_IM_22)
* [23) Creating a logger class](Qt_IM_23)
* [24) Creating categories](Qt_IM_24)

#### Encoding

* [25) ASCII](Qt_IM_25)
* [26) UTF-8](Qt_IM_26)
* [27) Base64](Qt_IM_27)
* [28) Hex](Qt_IM_28)
* [29) QTextCodec](Qt_IM_29)

#### Working with qCompress and qUncompress

* [30) Compressing data](Qt_IM_30)
* [31) Compressing a file](Qt_IM_31)

#### Serialization

* [32) Serializaing QObjects](Qt_IM_32)
* [33) Serializaing a class](Qt_IM_33)
* [34) Serialize to JSON](Qt_IM_34) : 생략
* [35) Serialize to XML](Qt_IM_35) : 생략

#### Algorithm

* [36) qDeleteAll](Qt_IM_36)
* [37) qFill](Qt_IM_37)
* [38) qSort](Qt_IM_38)
* [39) qEqual](Qt_IM_39)
* [40) Custom Macros](Qt_IM_40)

#### Working with the operating system

* [41) QSysInfo](Qt_IM_41)
* [42) QProcess](Qt_IM_42)
* [43) Exit codes](Qt_IM_43)
* [44) QProcess - command line](Qt_IM_44)

#### Timers

* [45) QTimer - sigle shot](Qt_IM_45)
* [46) QTimer - Timeout](Qt_IM_46)
* [47) QFileSystemWatcher](Qt_IM_47)

#### Meta Information

* [48) QMetaObject](Qt_IM_48)
* [49) QMetaObject - Exploring objects](Qt_IM_49)
* [50) QMetaObject - setProperty](Qt_IM_50)
* [51) Q_CLASSINFO](Qt_IM_51)
* [52) Q_DISABLE_COPY](Qt_IM_52)

#### Design Patterns

* [53) Singleton Pattern](Qt_IM_53)
* [54) Builder Pattern](Qt_IM_54)
* [55) Factory Pattern](Qt_IM_55)

---

### T

* [Thread, Mutex](Qt_Thread_Mutex)

---

### S

* [SIGNAL and SLOT](Qt_Signal_Slot)

---

### ㅈ

* 자료형 변환
    * [QString to const char](Qt_Qstringtochar) : `str1.toStdString().c_str();`
    * [int to QString](Qt_inttoQstring) : `QString s = QString::number(i);`
