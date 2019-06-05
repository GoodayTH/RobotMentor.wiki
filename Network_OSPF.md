* [참고사이트](https://zigispace.net/302)
* [참고사이트2](https://www.netmanias.com/ko/post/blog/5476/ip-routing-network-protocol-ospf-shortest-path-tree/ospf-basic-part-1-build-of-shortest-path-tree-topology)
* [route ospf 설정](https://orthogonal.tistory.com/entry/%EB%8B%A4%EC%A4%91%EC%98%81%EC%97%AD-OSPF-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EA%B5%AC%EC%B6%95)

---

### OSPF(Open Shortest Path First) 이름그대로 최적의 경로를 추적해주는 라우팅 프로토콜(IGP)

> 상세한 설명은 어렵고 라우팅 프로토콜 중 하나라고 생각하자.

* 대규모 망에서 사용
* 설정방법이 어려움

#### 용어설명

* Adjancent neighbor : 라우팅 정보를 교환하는 주변 라우터
* LSA(Link State Advertisement) : OSPF에서의 라우팅 정보
* Process ID : 라우터에서 여러개의 OSPF가 동작시 해당 Process ID를 의미
* Router ID : LSA전송 시 포함되는 정보

---

### 역시 제일 좋은건 실제 어떻게 사용되나 보는 것!!!

![이미지](Network_OSPF_image_01.jpg)

> 다음 네트워크를 구성한다고 가정해보자.

> 인터페이스 설정도 중요하지만 여기서 핵심은 ospf설정이기에 인터페이스 설정은 아래로 생략

```s
# K-1 OSPF 설정
K-1(config)#router ospf 1
K-1(config-router)#network 172.17.10.0 0.0.0.255 area 10
K-1(config-router)#network 172.17.12.0 0.0.0.255 area 10
K-1(config-router)#network 10.1.1.0 0.0.0.255 area 10

# K-2 OSPF 설정
K-2(config)#router ospf 1
K-2(config-router)#network 172.17.20.0 0.0.0.255 area 0
K-2(config-router)#network 10.1.2.0 0.0.0.255 area 0
K-2(config-router)#network 172.17.12 0.0.0.255 area 10
K-2(config-router)#network 172.17.23.0 0.0.0.255 area 30
K-2(config-router)#exit
# K-2는 2개 이상의 영역에 걸쳐있는 라우터인 ABR(Area Border Router)이다.

# K-3 OSPF 설정
K-3(config)#router ospf 1
K-3(config-router)#network 172.17.30.0 0.0.0.255 area 30
K-3(config-router)#network 172.17.23.0 0.0.0.255 area 30
K-3(config-router)#network 10.1.3.0 0.0.0.255 area 30
K-3(config-router)#exit
```

> K-3에서 K-1으로 ping을 보내도 정상동작!

![이미지](Network_OSPF_image_02.jpg)

> K-1의 라우팅 테이블을 확인시 모든 네트워크로 라우팅이 됨을 확인 가능

![이미지](Network_OSPF_image_03.jpg)

---

### 인터페이스 설정법

```s
# K-1 인터페이스 설정
K-1(config)#int s0/0/0
K-1(config-if)#ip address 172.17.12.1 255.255.255.0
K-1(config-if)#no shutdown
K-1(config-if)#exit
K-1(config)#int fa0/0
K-1(config-if)#ip address 172.17.10.254 255.255.255.0
K-1(config-if)#no shutdown
K-1(config-if)#exit

# K-2 인터페이스 설정
K-2(config)#int s0/0/0
K-2(config-if)#ip address 172.17.12.2 255.255.255.0
K-2(config-if)#clock rate 56000
K-2(config-if)#no shutdown
K-2(config-if)#exit
K-2(config)#int s0/1/0
K-2(config-if)#ip address 172.17.13.1 255.255.255.0
K-2(config-if)#clock rate 56000
K-2(config-if)#no shutdown
K-2(config-if)#exit
K-2(config)#int fa0/0
K-2(config-if)#ip address 172.17.20.254 255.255.255.0
K-2(config-if)#no shutdown

# K-3 인터페이스 설정
K-3(config)#int s0/1/0
K-3(config-if)#ip address 172.17.13.2 255.255.255.0
K-3(config-if)#no shutdown
K-3(config-if)#exit
K-3(config)#int fa0/0
K-3(config-if)#ip address 172.17.30.254 255.255.255.0
K-3(config-if)#no shutdown
K-3(config-if)#exit

# K-1 Loopback 설정
K-1(config)#int lo 0
K-1(config-if)#ip address 10.1.1.1 255.255.255.255
K-1(config-if)#exit

# K-2 Loopback 설정
K-2(config)#int lo 0
K-2(config-if)#ip address 10.1.2.1 255.255.255.255
K-2(config-if)#exit

# K-3 Loopback 설정
K-3(config)#int lo 0
K-3(config-if)#ip address 10.1.3.1 255.255.255.255
K-3(config-if)#exit
```