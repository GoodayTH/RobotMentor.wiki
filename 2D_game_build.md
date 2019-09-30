### 프로젝트 정보

* 제작시작일 : 19.09.29
* 제작종료일 : 19.09.29
* 언어 : Modern C++
* IDE : Visual Studio 2017
* 라이브러리 : vcpkg(opengl, glew, glfw3)
* GitHub 주소 : https://github.com/GoodayTH/GameDevPracticePackage
* Fork 원 주소 : https://github.com/jmhong-simulation/GameDevPracticePackage
* vcpkg 주소 : https://github.com/microsoft/vcpkg

---

### Vcpkg 설치 방법

> 비쥬얼 스튜디오 외부 라이브러리 관리

1. https://github.com/microsoft/vcpkg 에 접속하여 clone 한다.
2. bootstrap-vcpkg.bat을 cmd창에서 실행한다.
3. vcpkg가 빌드된다.

---

### 원하는 Vcpkg 라이브러리 설치

```s
vcpkg.exe search eigen3
```

> eigen3라는 라이브러리가 설치가능한 라이브러리인지 검색한다.

---

```s
vcpkg.exe list
```

> 설치된 라이브러리 리스트를 보여준다.

---

```s
vcpkg.exe install boost:x64-windows
```

> 만약 뒤에 `:x64-windows` 가 빠진다면 32bit로 설치가 된다.
>
> (참고) 만약 CMake가 설치되지 않은 상태라면 CMake를 먼저설치하기에 시간이 조금 걸린다.

---

```s
vcpkg.exe integrate install
```

> 설치된 라이브러리를 자동으로 Visual Studio에서 include 시켜준다.

---

### 직접해보자

```s
vcpkg.exe install opengl:x64-windows
vcpkg.exe install glew:x64-windows
vcpkg.exe install glfw3:x64-windows
```

> 빌드가 안될경우 언어팩 문제일 수 있다. 한국어 -> 영어로 변경 후 다시 해보자.
>
> https://github.com/microsoft/vcpkg/issues/8389

---

### 프로젝트 빌드

* GitHub 주소 : https://github.com/GoodayTH/GameDevPracticePackage

> 를 빌드한다. 참고로 Windows 10 SDK가 필요하다.