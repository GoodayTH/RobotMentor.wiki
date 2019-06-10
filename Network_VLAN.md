* [참고사이트](https://onecellboy.tistory.com/278)

---

### VLAN(Virtual Local Area Network)

### tagged / untagged의 개념을 알기 위해선 Trunking(트렁킹)의 개념을 먼저 알아야한다.

![이미지](Network_VLAN_Image_01.jpg)

> 위 그림과 같이 Router(Switch)가 여러개 이고 그 Router내부에 VLAN을 구성할때 다른 Router와 한 VLAN을 이루고 싶을때 Trunking을 쓴다.
>
> 예를 들어 위 그림에서는 VLAN10망을 보면 Router는 다르지만 VLAN은 VLAN10을 공통으로 쓰고있음을 알 수 있다.

> 이때 사용되는기술이 Tagging인데 VLAN을 구분하기 위한 테그를 붙인다고 해서 Tagging이라 한다.
