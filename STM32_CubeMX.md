* [CubeMx Download](https://www.st.com/en/development-tools/stm32cubemx.html)
* [STM32 Tutorial(YouTube)](https://www.youtube.com/watch?v=FAv0LO5E2TM&list=PLfExI9i0v1sn-GXGKpH1Rgjta04-30Z6u)
* [NUCLEO-F429ZI Pinout](https://os.mbed.com/platforms/ST-Nucleo-F429ZI/)
* [STM32 Step by Step Tutorial](https://www.st.com/content/st_com/en/support/learning/stm32-education/stm32-step-by-step.html)

---

### Windwos

> STM32 Step by Step Tutorial을 보고 진행

#### Install STM32CubeMX

* [다운로드 Homepage](http://www.st.com/stm32cubemx)에서 다운 버전은 4.24추천
* [설명 YouTube](https://www.youtube.com/watch?v=szMGedsp9jc&feature=youtu.be)

> 설치는 그냥 넥스트 연속~

> STM32CubeMX는 STM32 칩의 세팅을 위해 설치한다.

#### Install TRUESTUDIO

* [다운로드 Homepage](https://atollic.com/truestudio/)

> 역시 설치는 넥스트의 연속~

> TRUESTUDIO 코딩을 위한 설치

#### Install STM32CUBEPROG

* [다운로드 Homepage](https://www.st.com/STM32CubeProg)

> 역시 설치는 넥스트의 연속~

> STM32CUBEPROG는 보드에 디버깅 및 소스다운을 위한 USB드라이버 다운을 위해서 설치한다.

#### Install FIREWARE Example package

1. STM32CubeMX 실행
2. Help -> Embedded Software Packages Manager
    * 보드에 맞는 STM32 Package를 설치해야함 현재 사용하는 보드는 **NUCLEO-F429ZI**
    * **STM32F4**로 설치하면 됨!
    > 설치시간이 오래걸리기에 주의할 것

> STM32 보드 Example 코드를 다운로드함.

#### Blinking LED Test

> 1. STM32CubeProgrammer 실행
> 2. 오른쪽 위의 ST-LINK 설정 후 Connect

![이미지](STM32_CubeMX_Image_01.png)

> 3. Log의 Serial number를 복사한다. (나중에 쓸 예정)

![이미지](STM32_CubeMX_Image_02.png)

> 4. TrueSTUDIO 실행 -> 작업공간 선택<br>
> 5. 파일 -> Import Project from File Systems or Archive 선택<br>
> 6. Directory.. -> Usr\STM32Cube\Repository\STM32Cube_FW_F4_V1.19.0\Projects\STM32F429ZI-Nucleo\Exmaples ...<br>
> 7. 원하는 Example선택 (여기서는 GPIO_IOToggle)<br>

![이미지](STM32_CubeMX_Image_03.png)

![이미지](STM32_CubeMX_Image_04.png)

> 마지막의 폴더만 import해야한다.

![이미지](STM32_CubeMX_Image_05.png)

> Import된 모습

![이미지](STM32_CubeMX_Image_06.png)

![이미지](STM32_CubeMX_Image_07.png)

> 빌드 전 세팅

> 디버그를 해본다.

![이미지](STM32_CubeMX_Image_08.png)

> 디버그 모드로 정상동작

![이미지](STM32_CubeMX_Image_09.png)

> 위 버튼으로 실행해본다.

---

### Linux

* [Wiki page](https://github.com/ros2/freertps/wiki)
* [Github page](https://github.com/ros2/freertps)

> 190531 : 리눅스 환경에서 제대로 지원을 하지 않는 듯... 일단 STM32_CubeProgrammer부터 설치가 안되고 FreeRTPS가 make되지 않음...
>
> 포기하고 STM32와는 Ethernet통신만 만들어보자..