### Qt Core Intermediate with C++ 정리

> 모든 코딩은 Visual Studio 2019 with Qt로 진행함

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
* [56) Pool Pattern](Qt_IM_56)
* [57) D-Pointer](Qt_IM_57)