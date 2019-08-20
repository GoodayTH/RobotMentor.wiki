* [소스코드](https://github.com/GoodayTH/MFC_Binary_View_2)

---

<img src="mfc_speed_2_1.png" width="50%" height="50%">

> 기존의 컨트롤(예를들어 ListBox, ListCtrl 등...) 빠르게 갱신되는 데이터를 전시할 시(임의의 난수 500개 정도만 하더라도) 매우 심하게 깜빡거린다.
>
> 이렇게 깜빡이는 이유는 MFC는 실시간데이터 갱신을 위해 만들어진 컨트롤들이 아니라 정적인 데이터를 컨트롤 하기 위해 만들어졌기때문.
>
> 이를 해결하기 위해서는 자신만의 컨트롤을 생성해야한다.

---

> 우선 내가 만들 컨트롤을 위치시키기 위해서 Picture Ctrl을 사용한다.

<img src="mfc_speed_2_2.png" width="50%" height="50%">

> 다음으로 나만의 MFC 컨트롤을 생성한다.

<img src="mfc_speed_2_3.png" width="50%" height="50%">

> 사용할 메시지를 등록한다.

<img src="mfc_speed_2_4.png" width="50%" height="50%">

---

> 소스코드는 길기에 위 소스코드 참조


