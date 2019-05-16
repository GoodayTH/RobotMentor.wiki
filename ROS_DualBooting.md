듀얼부팅(DualBotting)
===

> 듀얼부팅의 시작 OS가 윈도우라고 가정하고 시작합니다.

### 현재 OS가 bios인지 UEFI인지 확인하기

```
# Windows + R (실행)
$ msinfo32
```

> 현 시스템이 UEFI 인지를 먼저 확인합니다.
>
> 참고) [UEFI란?](http://usinan.blogspot.com/2018/01/bios-vs-uefi.html)
>
> 현재 bios에 따라 rufs에서 부팅디스크 만드는 방법이 달라 집니다.

---

### 파티션 만들기

```
# Windows + R (실행)
$ diskmgmt.msc
```

볼륨 축소를 통하여 파티션을 하나 유지

> 주의) 부팅디스크에 만들어야함.
>
> 참고) 축소된 볼륨만큼 새로운 파티션이 생성됨.
>
> 주의) 주 파티션은 4개 이상 만들수 없음.
>
> [주파티션 제한](https://kldp.org/node/55949)

---

### Ubuntu 설치

> rufus로 부팅 USB만드는 것을 추천함.

* Swap 영역 - 4096 할당(추천)
* EXT4 저널링 파일 시스템 - 나머지 할당(/)

---

### 참고사이트

* [사이트](https://jimnong.tistory.com/676)
* [rufus 홈페이지](https://rufus.ie/)