* [참고사이트](https://www.youtube.com/watch?v=84IAJDuJdxc&list=PLUaCOzp6U-RqMo-QEJQOkVOl1Us8BNgXk&index=21)
* [CAN 통신 설명](https://www.fescaro.com/2016/10/can-%ED%86%B5%EC%8B%A0%EC%9D%98-%EC%9D%B4%ED%95%B4/)

---

### CAN(Controller Area Network) 통신이란?

![이미지](STM32_Tutorial_17_Image_01.png)

> CAN 통신의 특성은 다음과 같다.
1. 메시지 지향성 프로토콜
2. 보완적 에러 감지 메커니즘
3. 멀티 마스터 능력
4. 결점이 있는 노드 감지 및 비활성 기능
5. 전기적 노이즈에 강함
6. 저렴한 가격 및 구성의 용이성

![이미지](STM32_Tutorial_17_Image_02.png)

> 자세한 설명은 참고사이트 참조할 것

---

### 통신 방법 비교

![이미지](STM32_Tutorial_17_Image_03.png)

> 통신선 + 그라운드선 = 각 통신에서 필요한 라인의 개수이다.

![이미지](STM32_Tutorial_17_Image_04.png)

> CAN의 경우 차동 신호로 통신하기에 GND 연결이 불 필요!

### CAN통신에 대해서 좀 더 알고 싶다면??

* http://www.fescaro.com/2016/10/can-통신의-이해
* http://www.ni.com/white-papaer/2732/ko/
* http://joondong.tistory.com/23

---

### CAN 데이터 프레임 구조

![이미지](STM32_Tutorial_17_Image_05.png)

![이미지](STM32_Tutorial_17_Image_06.png)

> * ID : ID
> * DLC : 데이터가 몇 바이트인지(최대 8바이트)
> * CRC : 오류체크 기능
> * EOF : End of Frame

---

### 코드생성

> CubeMX 실행

![이미지](STM32_Tutorial_17_Image_07.png)

> CAN활성화

![이미지](STM32_Tutorial_17_Image_08.png)

![이미지](STM32_Tutorial_17_Image_09.png)

> Configuration 세팅

---

### 코드분석

```c

```



