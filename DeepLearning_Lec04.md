* [참고사이트](https://www.youtube.com/watch?v=kPxpJY6fRkY&list=PLlMkM4tgfjnLSOjrEJN31gZATbcj_MpUm&index=9&t=3s)

---

> 하나의 변수가 아니라 여러 변수를 이용한 Linear regression

### Recap

> 우선 복습

* Hypothesis(가설)
* Cost(lost) function
* Gradient descent algorithm - cost를 최적화 하는 알고리즘

![이미지](DeepLearning_Lec04_image_01.png)

> 지금까지는 하나의 input variable을 이용했다.

---

### 여러개의 input일때는??

![이미지](DeepLearning_Lec04_image_02.png)

> 퀴즈1, 퀴즈2, 중간고사 점수를 바탕으로 결과를 도출해본다.

![이미지](DeepLearning_Lec04_image_03.png)

> cost 함수를 다음과 같이 유추할 수 있다.
>
> 그런데? input의 개수가 많아질수록 식을 매번 수정해야하나? -> Matrix를 이용해보자.

![이미지](DeepLearning_Lec04_image_04.png)

> 다음과 같은 방식으로 Matrix를 표현이 가능하다.
>
> 실제 데이터에 적용해보자

![이미지](DeepLearning_Lec04_image_05.png)

![이미지](DeepLearning_Lec04_image_06.png)

![이미지](DeepLearning_Lec04_image_07.png)
