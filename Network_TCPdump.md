* [참고사이트](https://moyaria.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4%EC%97%90%EC%84%9C-tcpdump-%EB%AA%85%EB%A0%B9%EC%96%B4%EC%9D%98-%EC%98%B5%EC%85%98-%EC%A0%95%EB%A6%AC)
* [참고사이트2](http://blog.naver.com/PostView.nhn?blogId=cjk1995&logNo=220701243705&parentCategoryNo=&categoryNo=4&viewDate=&isShowPopularPosts=true&from=search)

---

> 우선 tcpdump는 linux에서 사용이 가능하고 설치해야함!
>
> 그리고 와이어 샤크가 사용하기 훨씬 쉽다(GUI환경이라면 와이어샤크를 쓰자!)

---

### 예제로 설명

* `$ tcpdump -i eth0` : eth0 interface의 ethernet 송/수신 정보 확인
* `$ tcpdump -i eth0 src <ip>` : eth0 interface의 source <ip>의 패킷정보 보여줌
* `$ tcpdump -i eth0 dst <ip>` : eth0 interface의 dest <ip>의 패킷정보 보여줌
* `$ tcpdump tcp` : tcp인 것만 보여줌
* `$ tcpdump udp` : udp인 것만 보여줌

> and 옵션으로 조합이 가능하다.

* `$ tcpdump -i eth0 src <ip> and tcp port <port>` : eth0 interface의 source가 <ip> 이고 port가 <port>인 패킷정보

---

### icmp(ping) 분석

* `$ tcpdump -n -i eth0 icmp and src host <ip> and dst host <ip>` : 
* `$ tcpdump -i eth0 icmp` : 