* [참고사이트](https://post.naver.com/viewer/postView.nhn?volumeNo=16995308&memberNo=559061)

---

### 유닛테스트를 진행할 간단한 프로젝트 생성

> 빈 프로젝트 -> test_console.cpp를 생성한다.

![이미지](cpp_Unit_Test_Image_01.png)

```cpp
#include <iostream>

template <typename Type>
Type ReturnSameType(const Type& type)
{
	return type;
}

int main()
{

}
```

---

### 유닛테스트를 진행할 프로젝트 생성

![이미지](cpp_Unit_Test_Image_02.png)

> 테스트 코드를 삽입한다.

```cpp
#include "stdafx.h"
#include "CppUnitTest.h"
#include "../../UnitTest_Pro1/UnitTest_Pro1/test_console.cpp"

using namespace Microsoft::VisualStudio::CppUnitTestFramework;

namespace UnitTest1
{		
	TEST_CLASS(UnitTest1)
	{
	public:
		
		TEST_METHOD(TestMethod1)
		{
			// TODO: 테스트 코드를 여기에 입력합니다.
			Assert::AreEqual(ReturnSameType(true), true);
			Assert::AreNotEqual(ReturnSameType(true), true);
		}

        TEST_METHOD(PointerTest)
        {
            int * pInt = nullptr;
            Assert::IsNull(ReturnSameType(pInt));
        }

	};
}
```

> 테스트를 진행해 본다.
>
> 테스트 -> 실행 -> 모든 테스트

![이미지](cpp_Unit_Test_Image_03.png)