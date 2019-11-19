* [Github](https://github.com/GoodayTH/Qt_Core_IM_5)

---

> QList, QVector 차이점

```cpp
#include <QtCore/QCoreApplication>

#include <qlist.h>
#include <qvector.h>
#include <qdebug.h>


template<class T>
void fill(T& container) {
	for (int i = 0; i < 5; i++) {
		container.append(i);
	}
}

template<class T>
void display(T& container) {
	for (int i = 0; i < container.length(); i++) {
		if (i > 0) {
			auto current = reinterpret_cast<std::uintptr_t>(&container.at(i));
			auto previous = reinterpret_cast<std::uintptr_t>(&container.at(i - 1));

			auto distance = current - previous;

			qInfo() << i << "At : " << current << "Previous : " << previous << "Distance : " << distance;
		}
		else {
			qInfo() << i << &container.at(i) << "Distance : 0";
		}
	}
}

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	QVector<int> vect = QVector<int>();
	QList<int> list = QList<int>();

	fill(vect);
	fill(list);

	qInfo() << "vector";
	display(vect);

	qInfo() << "list";
	display(list);

	qInfo() << "Int takes " << sizeof(int) << "bytes of ram";

	// QVector uses continuous location in memory
	// QList uses what ever it can find in memory

	return a.exec();
}
```

> 아래 그림과 같이 List는 일정하게 메모리가 할당될 수 있으나
>
> 시스템의 설정에 따라 완전히 다른 값이 나오기도 한다.(랜덤이다)

![이미지](Qt_IM_5_Image_01.png)