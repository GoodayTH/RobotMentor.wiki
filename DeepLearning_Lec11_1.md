* [YouTube](https://www.youtube.com/watch?v=2-75C-yZaoA&list=PLlMkM4tgfjnLSOjrEJN31gZATbcj_MpUm&index=37&t=2s)
* [MaxPooling 실제 동작 시각화 확인](http://cs.stanford.edu/people/karpathy/convnetjs/demo/cifar10.html)

---

### POOL 이 뭔데?

![이미지](DeepLearning_Lec11_1_Image_01.png)

> 위 그림에서 보면 convolution 후 RELU 함수를 거치고 POOL을 진행하게 된다.
>
> 그런데 POOL은 뭐지??

![이미지](DeepLearning_Lec11_1_Image_02.png)

> 하나의 레이어를 뽑아 온 후 리사이즈를 통하여 일종의 셈플링을 하는 것을 말한다.
>
> 뭔소리야?

### ;;; 예를 들어보자

![이미지](DeepLearning_Lec11_1_Image_03.png)

> 4x4 매트릭스가 있고 이를 pool진행한다.
>
> pool은 2x2 매트릭스로 진행하며 stride는 2이다.
>
> output은 2x2가 되겠지?
>
> 여기서? pool의 결과는 어떤값을 넣어야하나??
>
> 예를 들어 첫 번째 붉은색 매트릭스의 1, 1, 5, 6중 pool을 진항하면 어떤값을 샘플링해야하지??
>
> max! -> 말 그대로 가장 큰 값을 샘플링!

![이미지](DeepLearning_Lec11_1_Image_04.png)
