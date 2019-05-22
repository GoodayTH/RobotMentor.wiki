* [참고사이트](https://webdir.tistory.com/188)

---

* 우분투 데스크탑 버전의 경우 **네트워크 매니저**의 이더넷 설정이 우선순위가 가장 높다.
* `/etc/resolv.conf` 혹은 `/etc/network/interfaces`를 수정하는 방법도 있다.

> 네트워크 매니저를 수정하는 방법은 쉽기에 다른 방법에 대해서만 설명<br>
> `/etc/resolv.conf`의 수정보다는 `/etc/network/interfaces`의 수정을 추천한다. (자세한 내용은 참고사이트 참조)

```s
$ sudo gedit /etc/network/interfaces
```

> `/etc/network/interfaces`의 내부는 다음과 같다.

```
# interfaces(5) file used by ifup(8) and ifdown(8)
auto lo
iface lo inet loopback
```

> 주소에 맞게 아래를 추가

```
# menual auto eth0 
iface eth0 inet static 
address 192.168.###.### 
netmask 255.255.255.0 
netwrok 192.168.###.0 
broadcast 192.168.###.255 
gateway 192.168.###.1 
dns-nameservers 168.126.63.1 168.126.63.2 8.8.8.8 
```

> 네트워크를 재시작하여 적용

```s
$ sudo /etc/init.d/networking restart
```