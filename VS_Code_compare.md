### 목차

* [코드 되돌리기](#코드-되돌리기)
* [코드 비교하기](#코드-비교하기)

---

### 코드 되돌리기

> 우선 Add-on으로 Git History를 설치한다.

![이미지](VS_Code_Compare_Image_01.png)

> Git History 버튼을 누른다.

![이미지](VS_Code_Compare_Image_02.png)

> 다음 버튼을 누른다.

![이미지](VS_Code_Compare_Image_03.png)

> 참고로 설명하면 checkout은 commit을 뒤로 돌리기에 상위 commit이 지워진다.
>
> revert의 경우 revert commit이 남게 된다
>
> 곧 깨끗하게 되돌리고 싶다면 checkout, 남기고 되돌리고 싶다면 revert를 해야한다.

> revert를 하게되면 일바적으로 아래와 같이 충돌이 발생

![이미지](VS_Code_Compare_Image_04.png)

> Accept All Incoming으로 처리한다.

![이미지](VS_Code_Compare_Image_05.png)

> 파일이 변경이 되고 stage에 올린 후 저장 commit을 진행

![이미지](VS_Code_Compare_Image_06.png)

---

### 코드 비교하기

> 코드 비교는 Git History를 클릭시 아래와 같은 read content가 뜬다.

![이미지](VS_Code_Compare_Image_07.png)

> 비교를 원하는 파일을 선택 후 Compare against workspace file 클릭

![이미지](VS_Code_Compare_Image_08.png)

![이미지](VS_Code_Compare_Image_09.png)