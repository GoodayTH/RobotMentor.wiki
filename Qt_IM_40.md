* [Github](https://github.com/GoodayTH/Qt_Core_IM/tree/master/Qt_Core_IM_40)

---

> 여기서 하고싶은 말은 아래와 같이 `add`라는 매크로를 생성시 자료형에 주의해야한다는 점이다.
>
> 모든 자료형이 다 들어가고 그에 따른 예상치 못한 문제가 발생 할 수 있다.

```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>

// Custon macro
#define add(a, b) a+b

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	// Easy ... but dangerous
	qInfo() << add(1, 2);			// 3

	// Lets break it
	qInfo() << add("test", 22);		// 완전히 이상한 문자가 출력

	qInfo() << add(true, true);		// 2

	// qInfo() << add("test","\n");// Error

	return a.exec();
}
```