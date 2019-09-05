* [참고사이트](https://www.youtube.com/watch?v=Hax03rCn3UI&list=PLlMkM4tgfjnLSOjrEJN31gZATbcj_MpUm&index=5&t=0s)

---

### regression 정의

* regression : Ex> 공부 시간에 따른 내 성적

![이미지](DeepLearning_L01_image01.png)

> 위 그림과 같이 supervised의 범위가 주어지면 그 범위에 따른 트레이닝을 통해 내 성적을 구하는 방식이 regression 방식이다.

---

### Example

> Regression(data)가 아래와 같다고 가정해보자.

![이미지](DeepLearning_Lec02_Image_01.png)

> 데이터를 그래프로 그려보자

![이미지](DeepLearning_Lec02_Image_02.png)

> 위 그래프를 통해 하나의 리니어(Linear)한 가설(Hypothesis)을 만들 수 있는데

![이미지](DeepLearning_Lec02_Image_03.png)

> 대략적 그래프는 아래와 같은 식으로 유추 될 수 있을 것이다.

![이미지](DeepLearning_Lec02_Image_04.png)

> 어떤 선이 우리가 원하는 hypothesis일까??

![이미지](DeepLearning_Lec02_Image_05.png)

> 실 데이터와 가설사이의 데이터 거리가 가까울수록 좋은 데이터이다.

#### Cost(Loss) function 

> 가설과의 거리가 가장 가까운 그래프를 찾는다.

![이미지](DeepLearning_Lec02_Image_06.png)

![이미지](DeepLearning_Lec02_Image_07.png)

![이미지](DeepLearning_Lec02_Image_08.png)

> Linear Regression의 숙제는 cost의 값을 가장 작게하는데 있다.
>
> Linear Regression : cost를 가장 작게하는 W, b를 구해보자

![이미지](DeepLearning_Lec02_Image_09.png)

> 우리가 해볼 것은 cost를 최소화 하는 각종 알고리즘을 사용해볼 예정!