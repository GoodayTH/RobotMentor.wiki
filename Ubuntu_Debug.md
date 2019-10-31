* [참고사이트](https://m.blog.naver.com/PostView.nhn?blogId=tipsware&logNo=220991849234&proxyReferer=http%3A%2F%2Fwww.google.com%2F)
* [Visual Studio 2017 다운로드](https://visualstudio.microsoft.com/ko/vs/older-downloads/)

---

> 참고사이트의 설명이 너무 좋아서 별도의 설명없음.. 

### 목차

#### Hyper-V

* [Hyper-V Ubuntu 18.04 올리기](#Hyper-V-Ubuntu-18.04-올리기)
* [Hpyer-V Internet 연결](#Hpyer-V-Internet-연결)
* [Hyper-V Network 확인하기](#Hyper-V-Network-확인하기)
* [Hyper-V g++ 설치](#Hyper-V-g++-설치)
* [Hyper-V openssh 설치](#Hyper-V-openssh-설치)
* [Hyper-V openssh 방화벽 해제](#Hyper-V-openssh-방화벽-해제)

#### Visual Studio 2017

* [VS2017과 Ubuntu 연결하기](#VS2017과-Ubuntu-연결하기)

---

### Windows10 Hyper-V 기반 Ubuntu 18.04 VS2017 Debug

### Hyper-V Ubuntu 18.04 올리기

> 쉽기에 생략
>
> * 경험상 Ubuntu 16.04를 안쓴이유는 Hyper-V와 호환성이 좋지 않기때문... 그리고 오래되기도 오래됐고...
> * 16.04 Virtual Machine에서 SSH 접속이 안됨, 왜 그런지는 잘..

![이미지](Ubuntu_Debug_Image_01.png)

---

### Hpyer-V Internet 연결

![이미지](Ubuntu_Debug_Image_02.png)

![이미지](Ubuntu_Debug_Image_03.png)

![이미지](Ubuntu_Debug_Image_04.png)

---

### Hyper-V Network 확인하기

```s
$ sudo apt-get update
$ sudo apt-get upgrade
```

```s
# for ifconfig
$ sudo apt-get install net-tools
```

---

### Hyper-V g++ 설치

```s
$ sudo apt-get install g++
```

---

### Hyper-V openssh 설치

```s
$ sudo apt-get install openssh-server
```

---

### Hyper-V openssh 방화벽 해제

```s
# for ufw status
$ sudo ufw status
$ sudo ufw status vervose

# for ufw enable
$ sudo ufw enable

# check ufw enable
$ sudo ufw status vervose

# allow ssh ufw
$ sudo ufw allow ssh commnet 'ssh'
```

---

### VS2017과 Ubuntu 연결하기

> 필수 패키지 설치확인

![이미지](Ubuntu_Debug_Image_05.png)

![이미지](Ubuntu_Debug_Image_06.png)

> 도구 -> 옵션 -> 플랫폼 간 -> 연결 관리자 -> 추가

![이미지](Ubuntu_Debug_Image_07.png)

![이미지](Ubuntu_Debug_Image_08.png)
