TF01 : TF란 무엇인가?
===

> 구현은 다음 장에서 할 예정이니 아래는 이론적으로 알아두자.
>
> 사실 아직은 잘 몰라도 된다 이후 강의를 모두 보고 다시 여기를 보면 이해가 될 것!

> (정리) 그래서 TF가 뭔데??<br>
> 
> TF publisher가 뭐하는 앤데?? <br>
> 상위 Frame에 내 위치를 통보해주는 역할을 한다.<br>
>
> 그게 왜 필요한데??<br>
>
> 서로 상대적인 위치를 알고있어야 하니깐??<br>
> 이건 subscriber를 보면 더 정확히 알 수 있다!<br>

### TF란 뭔가?

> 예를 들어 설명하겠다.

![이미지](ROS_whatistf_image1.png)

> base_link위에 base_laser가 있고 두 상대적 거리는 x : 0.1m, z : 0.2m이다.<br>
> 하고 싶은 것은 base_link가 움직임에 따라서 상대적으로 base_laser가 얼마나 움직이는지 확인하는 것이다.

![이미지](ROS_whatistf_image2.png)

> 두 가지만 기억

1. BroadCast : sendTransForm을 통하여 상대적 포지션을 저장함 [참고코드](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20broadcaster%20%28C%2B%2B%29)
2. Listner : lookupTransform을 통하여 상대적 포지션을 받아옴 [참고코드](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20listener%20%28C%2B%2B%29)

![이미지](ROS_whatistf_image3.png)

> 물론 Listner에서도 상대적 포지션을 변경할 수 있음

![이미지](ROS_whatistf_image4.png)


---

### 참고사이트

* [사이트:시뮬레이션](http://wiki.ros.org/tf/Tutorials/Introduction%20to%20tf)
* [사이트:브로드케스터](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20broadcaster%20%28C%2B%2B%29)
* [강의](https://subak.io/?p=636)
* [tf 이론설명](https://web.ics.purdue.edu/~rvoyles/Classes/ROSprogramming/Lectures/TF%20(transform)%20in%20ROS.pdf)