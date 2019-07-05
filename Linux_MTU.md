LinuxMTU
===

### MTU 사이즈 확인 및 세팅

```
$ ip link show eth0
# MTU 사이즈 확인

$ ip link set eth0 mtu 9000
# MTU 사이즈 세팅
```

### MTU가 고정되면 딱 그 사이즈로만 송신이 가능한가?

socket api를 통해 `send()`함수를 쓰면 딱 MTU사이즈만큼만 사용이 가능한가?

`No~~`

> socket api `setsocketopt`에서 SO_RCV_BUF, SO_SND_BUF에서 수신/송신버퍼를 지정 할 수 있다.
>
> 지정된 버퍼 사이즈에 따라서 API에서 갖고 있다가 OS의 MTU사이즈에 맞추어 TCP/UDP통신을 진행하게 된다.
>
> 곧 api 사용자는 MTU사이즈까지 고려하지 않아도 된다.

---

### 참고사이트

 * [참고사이트](https://zetawiki.com/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4_%EC%9D%B4%EB%8D%94%EB%84%B7_MTU_%EB%B3%80%EA%B2%BD)
 * [MTU와 Socket API관계](https://kldp.org/node/33816)
* [Send/Recv 버퍼 변경해보기](http://egloos.zum.com/bruceKIM/v/1459382)