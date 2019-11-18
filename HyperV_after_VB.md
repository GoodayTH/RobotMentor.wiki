* [참고사이트1](https://stackoverflow.com/questions/50053255/virtualbox-raw-mode-is-unavailable-courtesy-of-hyper-v-windows-10)

---

### hypervisorlanchtype을 변경한다.

* 관리자모드 command(cmd) 창을 연다.
* `bcdeit` 실행

![이미지](HyperV_after_VB_Image_01.png)

* hypervisorlanchtype이 auto이거나 없다면 아래 명령어를 입력
* `bcdedit /set hypervisorlaunchtype off`
* 윈도우 재 실행

---

> 이 에러는 발생이유가 다양하기에 해결방법도 다양할 수 밖에 없다.
>
> 새로운 해결방법이 나온다면 아래 정리하도록 하겠다.