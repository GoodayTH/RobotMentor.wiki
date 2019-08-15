### RobotMentor Wiki Home

> 안녕하세요? 로봇을 학습하시는 분들에게 큰 도움이 되길바랍니다. 

---

### To do

1. Linux dd(Data Duplicator) 테스트하기

---

### 목차

* [C++](#Cpp)
* [MFC](#MFC)
* [Qt](#Qt)
* [ROS(Robot Operating System)](#ROS)
* [Linux(Ubuntu)](#Linux_Ubuntu)
* [Git](#Git)
* [Yolo Algo](#YOLO)
* [책 정리](#Book)
* [Others](#Others)

---

### 꿀 Tips~~

* [text파일비교 프로그램](Tips_text_Compare)

---

### Cpp

#### Code Example

* C/Cpp 함수사용법
    * [char* to string] : 
    `std::string Str = std::string(char);`
    * [자료형 변환](cpp_Change_data) :
    ```c
    ```
    * [C 스타일 문자열 가르기](cpp_strtok) : `strtok()`
    ```c
    char s1[30] = "The Little Prince";
    char* ptr = strok(s1, " ");
    while(ptr != NULL) {
        printf("%s\n", ptr);        // The / Little / Prince
        ptr = strtok(NULL, " ");
    }
    ```
* Coding Rules
    * [함수의 입출력 코딩표준](cpp_in_out_fn)
    * [클래스 생성자 예시](cpp_class_fn)
    * 배열 메모리 소멸시 주의 사항 : `delete[] Array;`
    * [상속의 clone 함수 예시](cpp_clone)
    * [Virtual Destructor](cpp_VD)
    * [Interface](cpp_Interface) : 선언과 구현을 분리해보자
* 통신
    * [TCP Send/Receive 설명 및 코드 예시](TCPSendRecv)
    * [UART 코드 예시](cpp_uart)
* Function으로 구현
    * [CSV 파일 생성 fn](cpp_make_csv)
    * [진수변환 : 10 to 2](cpp_10_2)
    * [진수변환 : 2 to 10](cpp_2_10)
    * [현재시간받기](cpp_recvtime)
    * [Linux shell ctrl+c 막기](cpp_ctrl_c)
    * [위/경도 거리 구하기](cpp_lat_lon_distance)
* [delegate](cpp_delegate) : 왜쓰는진 잘;;;

* [알아두면 좋은 것...](cpp_readable)

#### A

* [복사대입연산자(AssignmentOperator)](cpp_AssignmentO)
* [(C++11) auto](cpp_auto)

```c
// 1. 반복자
for(auto it = v.begin(); it != v.end(); ++it)
{
    // do
}

// 2. 템플릿 받기
MyArray<int>* a = new MyArray<int>(10);

// 아는걸 또 적고 싶지는 않아
auto* a = new MyArray<int>(10);
```

* [(C++11) array](cpp_array)

#### C

* [C++에서 제공하는 생성자 4개(Constructor)](cpp_Constructor) : Copy, Copy Assignment, Desturctor, Default constructor
* [cout](cpp_cout)
* [const](cpp_const)
* [extern "C"](cpp_externC) : C에서 C++함수 호출
* [(C++11) constexpr](cpp_constexpr) : 컴파일시에 const를 결정하고 싶다

#### D

* [Deep and Shallow Copy(깊은복사/얕은복사)](cpp_deep_shallow)
* [Default and Delete](cpp_default_delete)

#### E

* [explicit](cpp_explicit)
* [exception](cpp_exception) : C++에서 적절한 예외처리 하는법
* [(C++11) enum class](cpp_enum_class) : enum을 좀 더 명확하게 써보자.

#### F

* [Fiasco Problem](cpp_Fiasco)
* [friend](cpp_friend) : 외부에서 private접근 가능
* [파일 입출력 fstream](cpp_fstream) : fstream, istream, ostream 사용법
* [(C++11) Final](cpp_final)
* [(C++11) foreach](cpp_foreach)
* [(C++17) filesystem](cpp_filesystem)

#### G

* [getopt](cpp_getopt)

#### I

* [inline function](cpp_inline) : 빌드과정에서 코드를 복/붙!
* [암시적 형변환 (Implicit Type Conversion)](cpp_Implicit_Conversion)

#### L

* [list](cpp_list) : vector와 유사(=그냥 vector쓰자)
* [(C++11) Lambda](cpp_lambda)

#### M

* [Math.h](cpp_math) : round, floor, ceil, trunc 사용해보기
* [Map](cpp_map)
    * 장 - list, vector보다 탐색 속도 빠름
    * 단 - 자동정렬, 검색속도 O(1)
* [(C++11) unordered_map](cpp_unordered_map)

#### N

* [(C++11) Nullptr](cpp_nullptr)

#### O

* [Overloading(연산자오버로딩)](cpp_overloading)
* [(C++11) Override](cpp_override) : 가상함수의 오버라이드를 구체적으로 정의해보자.
* [(C++11) Offset](cpp_offset) : 멤버의 주소값 위치를 출력

#### Q

* [queue](cpp_queue) : FIFO 구조의 컨테이너

#### R

* [RAII](cpp_RAII) : 메모리 누수를 방지하기 위해서 메모리 할당을 한 곳에서 해지까지 모두하자
* [(C++11) R-value](cpp_r_value)

#### S

* [C에서 Sleep 사용하기](cpp_sleep) : `#include <unistd.h>`
* [string에 관하여](cpp_string) : string에 관한 설명
    * [string - 문자열 검색](cpp_string_find) : `string.find("~") != string::npos;`
* [struct](cpp_struct) : 구조체는 이렇게 쓰자
* [static](cpp_static) : 범위의 제한을 받는 전역변수
    * [static global 차이점](cpp_static_global)
* [STL Algorithm](cpp_STL_algorithm) : sort, find ...
* [STL 컨테이너 문제점](cpp_STL) : 그냥 Array를 쓰는것이 좋을때도 있다...
* [stack](cpp_stack) : LIFO 구조의 컨테이너
* [set](cpp_set) : Key만 있는 Map
* [(C++11) static_assert](cpp_static_assert) : 컴파일 시에 에러확인
* [(C++11) shared_ptr](cpp_shared_ptr)

#### T

* [함수 템플릿](cpp_func_template)
* [클래스 템플릿](cpp_class_template)
* [템플릿 특수화](cpp_specialization)
* [(C++11) Thread and Mutex](cpp_Thread_Mutex)
* [(C++11) Thread and 조건변수(Conditional Variables)](cpp_Thread_CV)
* [pthread](cpp_pthread)

#### U

* [Up/Down Casting](cpp_up_down_C)
* [(C++11) unique_pointer](cpp_unique_pointer)

#### V

* [vector](cpp_vector) : 
    * 장 - 원소임의접근 가능, 마지막 요소 삽입삭제빠름
    * 단 - 중간요소 삽입 삭제 느림, 재할당 속도 느림

#### W

* [(C++11) weak_ptr](cpp_week_ptr)

#### ㄱ

* [(C++11) 고정 정수형](cpp_고정정수형)
* [(C++11) 가변 인자](cpp_가변인자) : 매개변수를 가변적으로 조정가능

#### ㄷ

* [시스템 별 데이터 바이트 수](cpp_data_byte)

#### ㅁ

* [명시적 형 변환(Explicit casting)](cpp_Explicit_Casting)

#### ㅂ

* [복사생성자](cpp_복사생성자)

#### ㅅ

* [숫자표현법](cpp_num)
* [상속](cpp_상속)
* [삼항연산자(ternary condition)](cpp_ternary)

#### ㅈ

* [접근제어자(Access Modifier)](cpp_AM)

#### Design_Pattern

##### A

* [Adapter Pattern](Adapter_Pattern) : 특정 객체에 기능을 추가하고 싶을 때
* [Abstract Factory Pattern](Abstract_Factory_Pattern) : 관련있는 객체의 생성을 가상화 한다. 

##### B

* [Builder Pattern](Builder_Pattern) : 해당 오브젝트 생성시 필요한 생성의 단계를 자녀클래스에게 넘기는 형태
* [Bridge Pattern](Bridge_Pattern) : 오브젝트 함수의 구현부와 사용부를 나누어 쓰고싶을 때 

##### C

* [Composite Pattern](Composite_Pattern)
* [Chain of Responsibility Pattern](Chain_of_Responsibility_Pattern) : 알고리즘을 처리할 수 있는 기회를 체인처럼 메모리를 할당하며 부여
* [Command Pattern](Command_Pattern) : 알고리즘을 객체의 형태로 캡슐화하는 목적의 패턴

##### D

* [Decorator Pattern](Decorator_Pattern) : 동적으로 메모리를 할당하며 기능을 추가할 시 사용한다. 

##### F

* [Facade Pattern](Facade_Pattern) : 패턴이라 하기 힘듦, 일반적으로 OOP형태이다.
* [Flyweight Pattern](Flyweight_Pattern) : 데이터를 공유 사용하여 메모리를 절약할 수 있는 패턴 `많이 사용됨.`

##### M

* [Mediator Pattern](Mediator_Pattern) 
* [Memeto Pattern](Memeto_Pattern) : 객체의 상태 정보를 저장 및 복원하는 패턴

##### O

* [Observer Pattern](Observer_Pattern) : 등록된 각 객체로 알고리즘이나 데이터를 브로드 캐스트하고 싶을때 사용된다.

##### P

* [Prototype Pattern](Prototype_Pattern) : 생산 비용(메모리)가 높은 오브젝트의 복사 방법
* [Proxy Pattern](Proxy_Pattern) : 대리자로써 일을 맡기면 그 일을 처리하고 완료되면 그 결과를 알려주는 패턴

##### S

* [SingleTon Pattern](SingleTon_Pattern) : 단 하나의 객체를 생성하고 싶을 때
* [Strategy Pattern](Strategy_Pattern) : 객체의 추상적 접근 객체를 만들고 만든 추상적 객체를 바꿔가면서 쓰고 싶을 때
* [State Pattern](State_Pattern) : 동적으로 행동(알고리즘)을 교체해서 사용할 수 있다.

##### T

* [Template Method Pattern](Template_Method_Pattern) : 알고리즘의 구조를 정의 하고 정의한 자녀 클래스에서 구현하는 일반적 형태

##### V

* [Visitor Pattern](Visitor_Pattern) : 특정 객체에서 관리하는 오브젝트의 데이터에 알고리즘을 바꿔가며 접근하고 싶을 때 


---

### MFC

#### A

* [argv, argc 처리](mfc_argv_argc)

#### B

* [Button 색상 변경](mfc_button_color)

#### C

* [CImage 사용하기](mfc_CImage)
* [MFC 기본 클래스 정리](MFC_Class)
* [사용자 임의로 Color 변경가능하게 만들기](mfc_custom_color)
* [ComboBox 여러개 처리하기](mfc_ComboBox_multi) : 여러 콤보박스 동시에 처리

<center><img src="mfc_ComboBox_multi_Image_01.png" width="50%" height="50%"></center>

* [CString Fn 정리](mfc_CString)
* [Client Rect의 정의](mfc_Client_Rect)
* [ComboBox 입력 막기](mfc_ComboBox)

#### D

* [ 대화상자 추가하기(정형)](mfc_Dlg_add) : Modal Dlg 생성 후 에디스 박스를 통하여 데이터 주고 받기

<img src="mfc_Dlg_add_Image_01.png" height="70%" width="70%">

* [대화상자 추가하기(비정형)](mfc_Dlg_add_2) : Modaless Dlg 생성 후 사용자 지정 메시지를 통하여 데이터 주고 받기

<img src="mfc_Dlg_add_2_Image_02.png" width="70%" height="70%">

* [ 데이터 관리 클래스](mfc_Data_Manage) : CPtrArray, CPtrList 사용법
* [Dlg 받기](mfc_dlg) : `CWnd *pWnd = pDlg->GetDltItem(YOUR_CONTORL_ID);`
* [Dlg 이동막기](mfc_dlg_stop)
* [Double Buffer](mfc_DB)
* [Dlg 숨기기](mfc_hide_dlg)

#### E

* [Edit Control 읽기 쓰기](mfc_EditCtrl)

#### G

* [그래프 그리기](mfc_graph) : sine
* [그래프 그리기2](mfc_graph_2) : sine + cos + circle

* [그래프 그리기 응용1](mfc_graph_advance_1)
* [그래프 그리기 응용2](mfc_graph_advance_2)

##### GDI

* [Rotation](mfc_GDI_Rotation)
* [글자출력](mfc_GDI_text)

#### H

* [KeyBoard Hooking](mfc_Key_Hook)

#### L

* [ListCtrl](mfc_ListCtrl)

##### ListBox

* [ListBox + 예제 코드](mfc_ListBox)
* [ListBox 색상변경(OwnerDraw)](mfc_ListBox_Color)
* [ListBox OnwerDraw 라이브러리 만들기](mfc_ListBox_Library)
* [ListBox를 이용하여 색상 선택상자 만들기](mfc_Listbox_color_dlg)

#### N

* [NTP Client](mfc_NTP_Client) : 될 수 있으면 NTPClient 외부 프로그램을 사용하는 것을 추천.. 이걸로 직접 사용해보지는 않음.
* [NetWork Programming - 1](mfc_NetWork_1) : int 송/수신 구현
* [NetWork Programming - 2](mfc_NetWork_2) : 임의의 문자 송/수신 구현

#### M

* [Message 처리](mfc_Message)
* [모든 Edit Ctrl Message 처리해보기](mfc_Edit_Message)
* [대화 상자에서 메뉴 사용하기](mfc_menu)

<img src="mfc_menu_1.png" width="50%" height="50%">

#### P

* [Progress 컨트롤 만들기 - 1](mfc_progress_ctrl_1) : progress ctrl 기본 사용법 + 나만의 progress ctrl만들기

<img src="mfc_progress_ctrl_1_1.png" width="50%" height="50%">

* [Progress 컨트롤 만들기 - 2](mfc_progress_ctrl_2) : 나만의 progress ctrl을 CWnd기반으로 만들어보기

<img src="mfc_progress_ctrl_2_1.png" width="50%" height="50%">

* [패턴 브러쉬](mfc_pattern_brush) : pattern brush 사용법
* [패턴 브러쉬2](mfc_pattern_brush2) : pattern brush 실습

* [팝업 메뉴 사용하기 - 1](mfc_popup_1) : 리소스를 이용하여 팝업메뉴 이용

<img src="mfc_popup_1_1.png" width="50%" height="50%">

* [팝업 메뉴 사용하기 - 2](mfc_popup_2) : CMunu 클래스로 직접 구성

<img src="mfc_popup_2_1.png" width="50%" height="50%">

#### S

* [SDI기반 프로젝트 만들기 - 1](mfc_sdi_1) : 프로젝트 만들기

<img src="mfc_sdi_2_Image.png" width="50%" height="50%">

* [SDI기반 프로젝트 만들기 - 2](mfc_sdi_2)

<img src="mfc_sdi_2_4_Image.png" width="50%" height="50%">

* [윈도우의 기본 스크롤바 사용하기](mfc_scrollbar) : 스크롤바 기본적 사용방법

<img src="mfc_scrollbar_1_Image.png" width="50%" height="50%">

* [스크롤바를 사용해서 큰 그림 확인하기](mfc_scrollbar_image) : 이미지를 그대로 출력하여 스크롤바를 통해서 제어해보자.

<img src="mfc_scrollbar_image_1.png" width="50%" height="50%">

* [System Time](mfc_systemtime) : 시스템시간 얻기(systemtime) 3가지 방법
* [SetPixel](mfc_SetPixel) : 픽셀 그리기 및 속도 개선 방안
* [Slider Ctrl](mfc_Slider_ctrl)
* [SubClassing + 예제 코드](mfc_SubC)
* [Static Text Tips](mfc_Static_Text)

#### T

* [Timer1](mfc_timer) : Timer 사용방법
* [Timer2](mfc_timer_advanced) : Timer 사용방법 응용

> * [Thread and Mutex](mfc_ThreadMutex) : 아래 설명 따라가는게 더 좋음

##### CreateThread

* [Thread 정리1](mfc_Thread) : Single Thread 생성
* [Thread 정리2](mfc_Thread_2) : Multi Thread 생성
* [Thread 정리3](mfc_Thread_3) : Multi Thread 공통 데이터 관리

#### ㄱ

* [그라데이션 넣기](mfc_gradientfill) : gradientfill 사용
* [깜빡임 제거](mfc_MemoryDC) : MemoryDC를 이용하여 깜빡임 제거하기 + MemDC Class 생성

#### ㅁ

##### 멀티바이트, 유니코드에 관해서

* [멀티바이트, 유니코드 차이점](mfc_mul_uni)
* [_T("") and L"" 차이점](mfc_data_TL) : L"" : 유니코드 / "" : 멀티바이트 / _T("") 짬뽕
* [유니코드 to 멀티바이트](mfc_unitomul)

#### ㅅ

* [사용자 정의 윈도우 생성](mfc_custom_window)

#### ㅇ

* [이미지 로드](mfc_image_load)

#### ㅈ

##### 자료형

* [자료형정리](mfc_datatype)
* [CString to WCHAR (UniCode)](mfc_CStringtoWCHAR)

#### Example Code

* [간단한 사진 필터 구현하기](mfc_photo_filter)

<img src="mfc_photo_filter_7.png" width="50%" height="50%">

* [가격 계산 프로그램 만들기 - 1](mfc_calculator_1) : CCheckListBox 사용법

<img src="mfc_calculator_1_1.png" width="50%" height="50%">

* [가격 계산 프로그램 만들기 - 2](mfc_calculator_2) : 가격 계산 프로그램 기능추가

<img src="mfc_calculator_2_1.png" width="50%" height="50%">

* [가격 계산 프로그램 만들기 - 3](mfc_calculator_3) : 성능 개선

<img src="mfc_calculator_3_1.png" width="50%" height="50%">

* [중앙이 비고 80정도의 불투명도를 가진 윈ㄷ우 만들기](mfc_custom_window_2) : 

<img src="mfc_custom_window_2_1.png" width="50%" height="50%">

* [원 모양의 윈도우를 만들고 마우스로 이동하기](mfc_circle_window) : 파란색 원을 드래그하여 이동가능하게 만들기

<img src="mfc_circle_window_1.png" width="50%" height="50%">

* [파일 관리하기 - 1](mfc_file_manage_1) : 두 가지 방법으로 디렉터리 내부 출력하기

<img src="mfc_file_manage_1_Image.png" width="50%" height="50%">

* [파일 관리하기 - 2](mfc_file_manage_2) : 경로 이동하기

<img src="mfc_file_manage_2_Image.png" width="50%" height="50%">

* [파일 관리하기 - 3](mfc_file_manage_3) : 복사, 디렉토리 생성, 삭제, 경로 열기 추가

<img src="mfc_file_manage_3_Image.png" width="50%" height="50%">

* [뱀 게임 만들기](mfc_snake_game)

<img src="mfc_snake_game_Image.png" width="50%" height="50%">

* [뱀 게임 만들기(성능 개선)](mfc_snake_game_ad)

* [최근값을 유지하는 여러가지 방법](mfc_value) : 세 가지 방법으로 데이터 관리 (CPtrList, 배열 복사, 배열 쉬프트)

<img src="mfc_value_Image.png" width="50%" height="50%">

* [짝 맞추기 게임 만들기](mfc_same_1)

<img src="mfc_same_1_Image.png" width="30%" height="30%">

* [오목 프로그램](mfc_five)

<img src="mfc_five_Image.png" width="30%" height="30%">

* [도트 편집기 만들기](mfc_dot_edit)

<img src="mfc_dot_edit_Image.png" width="30%" height="30%">

* [연속으로 나열된 도형의 영역 체크하기 - 1](mfc_poly_1) : 연속된 네모 도형 중 하나를 선택하면 색상을 변경하고 싶다.

<img src="mfc_poly_1_Image.png" width="50%" height="50%">

* [연속으로 나열된 도형의 영역 체크하기 - 2](mfc_poly_2) : 다차원 배열의 네모 중 하나를 선택하면 색상 변경

<img src="mfc_poly_2_Image.png" width="50%" height="50%">

* [연속으로 나열된 도형의 영역 체크하기 - 3](mfc_poly_3) : 오목판 만들기

<img src="mfc_poly_3_Image.png" width="50%" height="50%">

* [그림을 확대하고 그림 크기에 맞게 윈도우 크기 변경하기](mfc_dlg_size) : CImage를 통한 이미지 확대 전시 예제

<img src="mfc_dlg_size_Image.png" width="50%" height="50%">

* [파일 열기 대화상자로 이미지 파일 선택해서 출력하기](mfc_dlg_image) : CImage를 통한 다이얼로그 이미지 전시

<img src="mfc_dlg_image_image_01.png" width="50%" height="50%">

* [대화상자의 컨트롤 중에서 Edit 컨트롤만 찾아서 문자열 설정하기](mfc_find_edit)
* [메모장 만들기](mfc_memo) : 에디트 컨트롤을 이용한 메모장, 불러오기, 저장 기능 추가
* [캘린더를 이용한 일정 메모장](mfc_calander) : calender ctrl 사용법
* [계산기 만들기](mfc_calculator) : 메시지 한 번에 처리하기
* [사각형 마우스 클릭해서 이동](mfc_mouse_click) : 클릭 후 이동하는 법
* [도형 마우스 클릭 후 이동](mfc_mouse_click_2) : 다각형 도형 리즌으로 잡은 후 클릭, 이동하는 법2
* [투명한 윈도우 제작](mfc_Dlg_Transparent)

##### 그림판 그려보기

* [그림판_1](mfc_Paint_1)
* [그림판_2](mfc_Paint_2)
* [그림판_3](mfc_Paint_3)
* [그림판_4](mfc_Paint_4)
* [그림판_5](mfc_Paint_5)
* [그림판_6](mfc_Paint_6)



---

### Qt

#### T

* [Thread, Mutex](Qt_Thread_Mutex)

#### S

* [SIGNAL and SLOT](Qt_Signal_Slot)

#### ㅈ

* 자료형 변환
    * [QString to const char](Qt_Qstringtochar) : `str1.toStdString().c_str();`
    * [int to QString](Qt_inttoQstring) : `QString s = QString::number(i);`

---

### ROS

#### 개발환경 구성

* [ROS 개발환경 구성](ROS_Install_and_Setting) : Dualbooting을 통한 Linux설치 및 ROS설치 방법
* [Qt IDE설치 방법](ROS_Qt_IDE) : ROS Qt IDE 설치방법 및 디버깅 방법
    * [Qt IDE UI Coding 방법](ROS_Qt_UI_Coding)

#### 빌드 및 코딩 관련

* [ROS노드 Linux 시작시 자동실행 방법](ROS_BackGround)
* [배열 ros msg 처리 pub & sub](ROS_Array_msg)

#### ROS 2.0

* [ROS 2.0 Install](ROS2_Install)
* [Run Demo](ROS2_Demo)

* [ROS2_01 : ROS2란?](ROS2_01)
    * ROS2.0 node 실행방법 : `$ ros2 run <package_name> <executable_file>`
    * ROS2.0 launch file 구성하는 방법
    * ROS2.0 패키지 구성방법 : `$ ros2 pkg create my_package --build-type ament_cmake --dependencies rclcpp`
    * 패키지확인방법 : `$ ros2 pkg list | grep <package_name>`
    * 컴파일 방법 : `$ colcon build --symlink-install --packages-select <package_name>`
    * 노드 구성방법 (cpp)
    * CMake 수정 사항
    * 생성된 노드 확인 : `$ ros2 node list` Or `$ ros2 node info /<node>`
    * ROS 환경변수 확인 : `$ export | grep ROS`
* [ROS2_02 : ROS1 Bridge](ROS2_02)
* [ROS2_03 : publish topic 생성](ROS2_03)
    * publish용 cpp 파일 구성방법
    * 생성된 topic 확인 방법 : `$ ros2 topic list | grep  '/counter'`
    * 생성된 메시지 확인 방법 : `$ ros2 msg show <message>`
* [ROS2_04 : subscribe topic 생성](ROS2_04)
* [ROS2_05 : service 생성1](ROS2_05) <- 작성 중
* [ROS2_06 : service 생성2](ROS2_06) <- 작성 중
* [ROS2_07 : ROS2를 이용한 Debugging](ROS2_07)
    * command line debugging
    * rviz debugging

#### STM32 chip

* [ROS 2 + STM32](ROS2_STM32) : ROS2.0에서 '16년 이후 commit 없음... 지원을 안하는 듯...

> ROS2 + STM32는 발전이 없기에 정리를 하지 않는다...

* [STM32 CubeMX Build](STM32_CubeMX)
* [STM32 Tutorial 01 : TrueSTUDIO 설치](STM32_Tutorial_01) : TrueSTUDIO 설치 및 사용보드 설명
* [STM32 Tutorial 02 : CubeMX 설치](STM32_Tutorial_02) : CubeMX 설치 및 HAL 설명
* [STM32 Tutorial 03 : GPIO LED 출력](STM32_Tutorial_03) : HAL_GPIO_WritePin, HAL_GPIO_ReadPin
* [STM32 Tutorial 04 : UART 통신](STM32_Tutorial_04) : HAL_UART_Transmit, HAL_UART_Receive
* [STM32 Tutorial 05 : UART printf](STM32_Tutorial_05) : printf로 UART출력하기
* [STM32 Tutorial 06 : UART를 수신시 인터럽트로 콜백하기](STM32_Tutorial_06)
* [STM32 Tutorial 07 : Text LCD 제어](STM32_Tutorial_07) : 미정리
* [STM32 Tutorial 08 : Timer](STM32_Tutorial_08) : Timer 설명 및 구현 방법 정리
* [STM32 Tutorial 09 : 외부 인터럽트 처리](STM32_Tutorial_09)
* [STM32 Tutorial 10 : PWM 제어1](STM32_Tutorial_10)
* [STM32 Tutorial 11 : PWM 모터제어](STM32_Tutorial_11)
* [STM32 Tutorial 12 : ADC(Analog Digital Convertion)](STM32_Tutorial_12)
* [STM32 Tutorial 13 : DAC(Digital Analog Convertion)](STM32_Tutorial_13)
* [STM32 Tutorial 14 : I2C 통신](STM32_Tutorial_14)
* [STM32 Tutorial 15 : SPI 통신](STM32_Tutorial_15)
* [STM32 Tutorial 16 : 데이터 관리](STM32_tutorial_16)
* [STM32 Tutorial 17 : CAN 통신](STM32_Tutorial_17)
* [STM32 Tutorial 18 : Ethernet 통신](STM32_Tutorial_18)

> TrueStudio 단축키 정리
> * F3 - 정의로 이동
> * F11 - 디버깅
> * Ctrl+Space - 자동완성
> * 그 이외 단축키 확인 - Ctrl+Shif+L

#### URDF - 로봇모델 제작하기

* [URDF01 : urdf파일 생성 및 모델 로딩방법](ROS_URDF_01) : 로봇모델을 어떻게 만들까?
* [URDF02 : urdf모델 생성 예제](ROS_URDF_02) : 움직이는 모델을 만들어보자
* [URDF03 : CAD모델 넣기](ROS_URDF_03)
* [URDF04 : URDF기능 추가](ROS_URDF_04) : collision(충돌영역), inertia(내적), Contact Coefficients(마찰계수)
* [URDF05 : Gazebo에 로봇 출력(Spawn)하기](ROS_URDF_05)
* [URDF06 : controller 추가](ROS_URDF_06)
* [URDF07 : xacro 모델 사용하기](ROS_URDF_07)
* [URDF08 : ROS Control에 관하여](ROS_URDF_08)

> * [URDF 관련 Tutorial](http://wiki.ros.org/urdf/Tutorials)
> * [SolidWorks to URDF Exporter](http://wiki.ros.org/sw_urdf_exporter)

#### TF - 모델의 상대적 위치 통보하기

* [TF00 : TF 강의 Setting](ROS_TF_00)
* [TF01 : TF란 무엇인가?](ROS_TF_01)
* [TF02 : TF보는 법](ROS_TF_02)
* [TF03 : publisher 구현](ROS_TF_03)
* [TF04 : subscriber 구현](ROS_TF_04)

> * [Tf 관련 Tutorial](http://wiki.ros.org/tf2/Tutorials)

### ROBOTIS - Dynamixel SDK

* [사이트](http://emanual.robotis.com/docs/en/software/dynamixel/dynamixel_sdk/overview/)

#### ROBOTIS - OpenManipulator

> 본 예제는 ROBOTIS의 OpenManipulator를 설명하는 예제입니다.<br>
> 기본적으로 참조한 사이트는 아래와 같습니다.<br>
> * [OpenManipulator Manual](http://emanual.robotis.com/docs/en/platform/openmanipulator_x/overview/)
> * [OpenManipulator 강의자료](https://drive.google.com/file/d/11MsmcZfBykXBoVt58sDPitEDGK_D4Md8/view)

* [PC 셋업 및 소스코드 클론](ROS_OP_PC_Set)
* [OpenManipulator Source 분석](OP_Code)
* [OpenManipulator source code구성을 이렇게 한 이유?](OP_Code_Explain)

> 실행은 아래 명령어를 통해서 실행할 수 있다.

```s
# gazebo launch
$ roslaunch open_manipulator_gazebo open_manipulator_gazebo.launch 

# Controller load
$ roslaunch open_manipulator_controller open_manipulator_controller.launch use_platform:=false

# rviz launch
$ roslaunch open_manipulator_description open_manipulator_rviz.launch

# GUI control
$ roslaunch open_manipulator_control_gui open_manipulator_control_gui.launch

# Keyboard control
$ roslaunch open_manipulator_teleop open_manipulator_teleop_keyboard.launch

# MoveIt control
$ roslaunch open_manipulator_controller open_manipulator_controller.launch use_moveit:=true use_platform:=false
```

> 각 launch file 및 설명

* [open_manipulator_gazebo.launch](ROS_OP_open_manipulator_gazebo)
    * [로봇모델설명(.xacro file)](ROS_OP_open_manipulator_urdf_xacro)
    * [controller 설명](ROS_OP_open_manipulator_controller_launch)
    * [controller 패키지 설명](ROS_OP_open_manipulator_controller_pkg)

#### ROBOTIS - Turtlebot3

> 본 예제는 ROBOTIS의 Turtlebot3를 설명하는 예제입니다.<br>
> 기본적으로 참조한 사이트는 아래와 같습니다.<br>
> * [Turtlebot3 Manual](http://emanual.robotis.com/docs/en/platform/turtlebot3/pc_setup/#pc-setup)

> [OpenCR HW](http://emanual.robotis.com/docs/en/parts/controller/opencr10/)

* [rosserial](TB3_rosserial) : udev 편집

```s
# Remote PC 에서 사용
$ roscore
$ ssh -p <port> <user>@<ip> # Turtlebot3로 접속
TB3$ roslaunch turtlebot3_bringup turtlebot3_robot.launch
$ export TURTLEBOT3_MODEL=burger
$ roslaunch turtlebot3_bringup turtlebot3_remote.launch
```

* turtlebot 실행 : [turtlebot3_robot.launch](turtlebot3_robot.launch.md)
* RemotePC 실행 : [turtlebot3_remote.launch](turtlebot3_remote.launch.md) - 로봇모델 파라미터선언

> * [OpenCR 아두이노 코드](TB3_OpenCR)
> 아두이노 Pub Data : sensor_state, firmware_version, imu, cmd_vel_rc100, odom, joint_states, battery_state, magnetic_field
>
> 아두이노 Sub Data : cmd_vel, sound, motor_power, reset

> * [OpenCR 내부 라이브러리 소스코드](https://github.com/ROBOTIS-GIT/OpenCR/tree/master/arduino/opencr_arduino/opencr/libraries/turtlebot3)

* [아두이노 IDE OpenCR 업로드](TB3_Arduino)
* [OpenCR rosserial TEST](TB3_OpenCR_rosserial_TEST)
* [OpenCR에서는 어떤 데이터를 뿌리나?](TB3_OpenCR_Pub_Sub)
* [OpenCR TF에 관하여](TB3_OpenCR_TF)

> 이제 Rviz를 실행해보자.

```s
rosrun rviz rviz -d `rospack find turtlebot3_description`/rviz/model.rviz
```

#### SLAM Node 실행

* [참고사이트](http://emanual.robotis.com/docs/en/platform/turtlebot3/slam/#run-slam-nodes)

```s
# Remote PC 에서 사용
$ roscore
$ ssh -p <port> <user>@<ip> # Turtlebot3로 접속
TB3$ roslaunch turtlebot3_bringup turtlebot3_robot.launch
$ export TURTLEBOT3_MODEL=burger
$ roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping
```

* [turtlebot3_slam 분석](turtlebot3_slam)

---

### Linux_Ubuntu

* [MTU 사이즈 확인 및 코드와 연관성](Linux_MTU)
* [/var/lib/dpkg/lock 잠금 파일을 얻을 수 없습니다. Error](Ubuntu_unlock_dpkg)
* [Visual Studio 2017 + Linux Debug](Ubuntu_Debug)
* [-bash: ./test.sh: /bin/bash^M 에러 해결](Ubuntu_bash^M)
* [리눅스 실행 시 bash 읽는 순서](Ubuntu_bash_read)
* [ethernet setting](Ubuntu_ethernet_setting)
* [make file](Ubuntu_make_file)
* [which, whereis, locate 비교](Ubuntu_which_whereis_locate)
* [Qt : cannot connect to x server](Ubuntu_connect_to_x_server)
* [Xming](Ubuntu_Xming) : PuttY GUI 출력
* [nc](Ubuntu_nc) : netcat명령 TCP, UDP 포트 메시지 확인
* [VNC](Ubuntu_VNC) : 우분투판 원격접속
* [Ubuntu Mate SSH 설정](https://yeopbox.com/%EC%9A%B0%EB%B6%84%ED%88%AC-%EB%A9%94%EC%9D%B4%ED%8A%B8-16-04-lts-ssh-%EC%9B%90%EA%B2%A9-%EC%A0%9C%EC%96%B4%EB%A5%BC-%EC%9C%84%ED%95%9C-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0/)
* [Ubuntu Screen Recoder](https://pinkwink.kr/913) : simplescreenrecorder 사용법 정리

---

### Git

* [쉬운건 한 번에](Git_start) : 생성 및 기본적 사용법 정리
* [이전 버전으로 돌리기](Git_revert) : revert, reset 두 가지만 기억하자
* [Branch에 관해서](Git_Branch) : 

---

### YOLO

* [Visual Studio + Yolo v3](YOLO_Install)
* [Pre-trained model 자료](YOLO_Pre_trained_model)
* [YOLO v3 demo rtsp 적용하기](YOLO_demo_RTSP)

* [YOLO v3 + MFC Custom Project 생성하기](YOLO_V3_MFC_CUSTOM)
* [YOLO v3 학습 시키기(with VS2017)](YOLO_V3_Training)
* [YOLO v3 학습성능 개선](YOLO_V3_Ad_Training)

> [YOLO v3 학습 및 Demo 사용 정리](YOLO_Start)

* [YOLO v3 Border Line 제거](YOLO_V3_Del_BorderLine)

---

### Network

#### A

* [ARP 란?](Others_ARP) : ip, mac 바인딩

#### D

* [DHCP 란?](Others_DHCP) : 자동 ip할당

#### R

* [라우팅 테이블 추가](Others_routing_table) : route add ~~
* [RIP 란?](https://bignet.tistory.com/29) : Routing Information Protocol - 주기적(30s)으로 라우팅정보를 송신해준다.

#### N

* [NAT 란?](Network_NAT) : ip주소 변환기

#### I

* [icmp](https://run-it.tistory.com/31) : Internet Control Message Protocol - 인터넷 제어 메시지 프로토콜 / 오류 메시지를 전송 받는데 주로 쓰인다. (Ping)

#### O

* [OSPF란?](Network_OSPF) : 라우팅 프로토콜 중 하나!

#### T

* [tcpdump 사용법](Network_TCPdump) : Command 판 와이어 샤크
* [tracert 사용법](Network_tracert) : 

#### V

* [VLAN tagged untagged](Network_VLAN) : 다른 라우터 사이의 VLAN
* [중요! VLAN에 관해서](Network_VLAN_Advanced) : 각 포트의 PVID 설정, VLAN의 각 포트 설정 이론

---

### Book

* [Optimized C++](Book_Optimized_C)

---

### Others

* [markdown 문법](Others_markdown)
