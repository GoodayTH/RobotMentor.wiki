* [참고사이트](https://medium.com/sunhyoups-story/%EC%A0%A0%ED%82%A8%EC%8A%A4%EB%A5%BC-github%EC%99%80-%EC%97%B0%EB%8F%99%ED%95%98%EC%97%AC-msbuild%EB%A1%9C-%EB%B9%8C%EB%93%9C%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95-bd7a8713ea4)

---

### 목차

* [Jenkins 다운로드](#Jenkins-다운로드)
* [Jenkins-MSBuild-Plug-in-설치](#Jenkins-MSBuild-Plug-in-설치)
* [Jenkins Item 등록](#Jenkins-Item-등록)

---

### Jenkins 다운로드

* [홈페이지](https://jenkins.io/)에서 Download
* 다운로드와 설치는 쉽기에 생략

> 설치 후 첫 로그인 시에 plug-in을 설치해야하는데 디폴드로 설치하자(아직은 어떤게 필요한지 모르니)

---

### Jenkins-MSBuild-Plug-in-설치

* http://localhost:8080 로 접속하자.

> Jenkins 관리 -> 플러그인 관리 -> 설치 가능에서 MSBuild 설치

![이미지](Jenkins_MSbuild_Image_02.png)

> Jenkins 관리 -> Global Tool Configuration -> MSBuild

![이미지](Jenkins_MSbuild_Image_03.png)

---

### Jenkins Item 등록

![이미지](Jenkins_MSbuild_Image_01.png)

> Jenkins -> 새로운 아이템 -> 아이템 이름적고 -> Freestyle project 클릭

![이미지](Jenkins_MSbuild_Image_04.png)

> Item에 접속 -> 구성 -> Build 및 git 등록

![이미지](Jenkins_MSbuild_Image_05.png)