* [참고사이트](https://www.snoopybox.co.kr/1630)

---

> 아래 둘 중 아무거나 써도 된다.

```
# windows
route print
or
netstat -r

# Linux
netstat -rn 
#or
netstat -r 
```

![이미지](Others_routing_table_image_01.png)

---

### 이 방법이 가장 좋음

```
# windows
route add -net <ip> netmask <mask> gw <gateway> dev <interface>

# Linux
route add -net <ip> netmask <mask> gw <gateway> dev <interface>
```

> <ip>주소로 가는 통신은 해당 gateway, interface를 통해서 통신해라는 뜻.

---

> 111.111.222.222주소를 111.111.111.1로 통신하고 싶다면?

```
route add 111.111.222.222 mask 255.255.255.255 111.111.111.1
```

> 만약 특정 네트웍인 111.111.222.xxx 에 대하여 라우팅 경로를 설정하고 싶다면

```
route add 111.111.222.0 mask 255.255.255.0 111.111.111.1
```