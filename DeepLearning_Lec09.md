* [YouTube](https://www.youtube.com/watch?v=GYecDQQwTdI&list=PLlMkM4tgfjnLSOjrEJN31gZATbcj_MpUm&index=25)

---

> 기존 문제점 XOR는 하나의 로직으로 구현이 힘들다
>
> 간단하네? 여러개의 로직을 두면 안되나?

![이미지](DeepLearning_Lec09_Image_01.png)

> 하지만 각 로직마다 weight, bias를 학습시키는 것이 힘들것이다.
>
> 얼마나 힘든지 볼까?
>
> 세 개의 로직으로 XOR을 만들어보자.

![이미지](DeepLearning_Lec09_Image_02.png)

![이미지](DeepLearning_Lec09_Image_03.png)

> x1 : 0, x2 : 0

![이미지](DeepLearning_Lec09_Image_04.png)

> x1 : 0, x2 : 1

![이미지](DeepLearning_Lec09_Image_05.png)

> x1 : 1, x2 : 0

![이미지](DeepLearning_Lec09_Image_06.png)

> x1 : 1, x2 : 1

> ??? 이리 간단하게 문제를 해결한건가?
>
> 우선 아래와 같은 방법으로 좀 더 간단하게 표현이 가능하다.

![이미지](DeepLearning_Lec09_Image_07.png)

![이미지](DeepLearning_Lec09_Image_08.png)

> 앞의 질문의 답을 한다.
> 
> 문제가 이리 간단한가?
>
> 역시 아니다. W1, W2, B1, B2를 트레이닝 하는 방법을 익히는게 이 문제 풀이의 핵심이고 아래에서 정리할 예정!
