* [참고사이트](https://jwprogramming.tistory.com/30)
* [참고사이트2](https://darksoulstory.tistory.com/72)
* [참고사이트3](https://bignet.tistory.com/37)

* [router에서 nat설정](https://bignet.tistory.com/75)

---

### NAT(Network Address Translation) 네트워크 주소 변환

> TCP/UDP 포트, 소스 및 목적지의 IP주소 등을 재기록하여 라우터를 통해 네트워크 트래픽을 주고 받는 역할을 해준다.

---

### Static NAT

![이미지](Network_NAT_Image_01.jpg)

하나의 내부 IP주소와 하나의 외부 IP주소를 1:1로 Mapping 시키는 방법이다.

변경시킬 주소를 미리 지정해 두었기 때문에 외부에서도 내부로 통신을 할 수 있다.

서비스를 제공하는 입장에서는 외부에서 공인IP로 접근해도 해당 서버로 연결이 되어야 하므로 이 방식을 사용한다.

---

### Dynamic NAT

![이미지](Network_NAT_Image_02.jpg)

여러 개의 내부 IP주소와 여러 개의 외부 IP주소를 동적으로 Mapping 시키는 방법이다.

외부 IP주소를 Pool로 만들어 놓고, 그 중에서 사용하지 않는 IP를 동적으로 Mapping 시킨다. 이 방식은 외부 IP의 수가 내부 IP의 수보다 적을 경우 사용한다.

IP : IP로 Mapping 되어 사용되기 때문에 사용중인 공인 IP는 다른 사설IP가 중복적으로 사용할 수 없다. 다시말해 변경된 내용이 NAT 테이블에 저장되어 있는 동안은 다른 사설 IP와 Mapping 되지 않는다.

---

### NAT-PAT

![이미지](Network_NAT_Image_03.jpg)

Dynamic NAT의 한 종류로, 하나의 공인IP를 다수의 사설IP가 공유하여 사용하는 방식이다.

변환된 IP만 보고 로컬호스트를 구분할 수 없기 때문에 포트 번호를 이용해서 주소를 Mapping 시키는 방법이다.

