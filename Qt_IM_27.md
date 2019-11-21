* [Github](https://github.com/GoodayTH/Qt_Core_IM_27)
* [Base64 설명](https://effectivesquid.tistory.com/entry/Base64-%EC%9D%B8%EC%BD%94%EB%94%A9%EC%9D%B4%EB%9E%80)

---

### 인코딩이란?

> 인코딩(encoding)이란 정보의 형태나 형식을 표준화, 보안, 처리 속도 향상, 저장 공간 절약 등을 위해 다른 형태나 형식으로 변환 처리하는 과정을 말한다.

### Base64 란

> Base64란 Binary Data를 Text로 바꾸는 Encoding 중 하나로 Binary를 6bit씩 잘라서 아래 매핑으로 인코딩한다.

![이미지](Qt_IM_27_Image_2.png)

![이미지](Qt_IM_27_Image_3.png)

### 왜 쓰는데??

> Base64로 인코딩하면 데이터의 양은 33% 증가한다??!!
>
> 그럼 왜쓰나??
>
> 문자를 전송하기 위해 설계된 Media(Email, HTML)을 이용해 플랫폼 독점으로 Binary Data(이미지, 오디오)를 전송할 필요가 있다면 ASCII로 인코딩 된 데이터는 몇가지 문제가 있다.
>
> ASCII는 7bit 인코딩이기에 1bit를 처리하는 방식
>
> 일부 제어문자 처리 방식
>
> 등의 문제로 Base64로 보내는것이 더 유리하다.

```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>


QString makeData() {
	QString data;
	for (int i = 0; i < 10; i++) {
		data.append("Hello\r\n");
	}

	return data;
}

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	QString data = makeData();
	QByteArray bytes(data.toLatin1());
	QByteArray encoded = bytes.toBase64();
	QByteArray decode = encoded.fromBase64(encoded);
	
	qInfo() << "Encoded: " << encoded;
	qInfo("");
	qInfo() << "Decoded: " << decode;
	

	return a.exec();
}
```

![이미지](Qt_IM_27_Image.png)