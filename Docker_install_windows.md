* [참고사이트 - 이론](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)
* [참고사이트 - 설치 및 실행](https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html)
* [참고사이트 - 이미지를 만들고 배포](https://subicura.com/2017/02/10/docker-guide-for-beginners-create-image-and-deploy.html)
* [Docker 무작정 따라하기](https://www.slideshare.net/pyrasis/docker-fordummies-44424016)

---

### 목차

* [Docker windows 설치](#Docker-windows-설치)
* [Docker ubuntu 16.04 container 올리기](#Docker-ubuntu-16.04-container-올리기)
* [이미지 검색](#이미지-검색)
* [컨테이너 목록 확인하기](#컨테이너-목록-확인하기)
* [실행중인 컨테이너 접속](#실행중인-컨테이너-접속)
* [컨테이너 중지하기](#컨테이너-중지하기)
* [컨테이너 제거하기](#컨테이너-제거하기)
* [이미지 목록 확인](#이미지-목록-확인)
* [이미지 다운로드하기](#이미지-다운로드하기)
* [이미지 삭제하기](#이미지-삭제하기)
* [또 다른 방법(GUI 사용)](#또-다른-방법(GUI-사용))

---

### Docker windows 설치

> 참고로 Docker Windows 버전은 Hyper-V기반으로 동작하기에 Virtual Machine(Virtual Box)의 동작이 안될 수 있다. 설치전 주의하자

* [Docker Desktop 다운로드 홈페이지](https://docs.docker.com/docker-for-windows/install/)

> 다운로드를 위해서 docker 가입이 필요하니 기억.. 공짜니 가입하고 다운 받자

![이미지](Docker_install_windows_Image_01.png)

> 설치완료되었는지 확인

```s
# cmd에서
$ docker version
```

![이미지](Docker_install_windows_Image_02.png)

> 윈도우에 설치되었다면 아래와 같이 확인할 수 있다.

![이미지](Docker_install_windows_Image_03.png)

![이미지](Docker_install_windows_Image_04.png)

---

### Docker ubuntu 16.04 container 올리기

```s
$ docker run ubuntu:16.04
```

![이미지](Docker_install_windows_Image_05.png)

```s
$ docker run --rm -it ubuntu:16.04 /bin/bash
```

> /bin/bash로 실행되었기에 실행 파일을 중지하면 컨테이너가 stop된다.

![이미지](Docker_install_windows_Image_06.png)

---

### 이미지 검색

```s
$ docker search ubuntu
```

![이미지](Docker_install_windows_Image_14.png)

---

### 컨테이너 목록 확인하기

```s
$ docker ps -a
```

![이미지](Docker_install_windows_Image_07.png)

---

### 실행중인 컨테이너 접속

```s
$ docker attach ${container name or ID}
```

> bash shell에서는 exit 혹은 Ctrl+d를 입력하면 컨테이너 정지
>
> Ctrl+p, Ctrl+q를 차례대로 입력하면 컨테이너를 정지하지 않고 빠져나온다.

---

### 컨테이너 중지하기

```s
$ docker ps 
# get container ID
$ docker stop ${container ID}
```

![이미지](Docker_install_windows_Image_08.png)

```s
$ docker ps
```

![이미지](Docker_install_windows_Image_09.png)

```s
$ docker ps -a
```

![이미지](Docker_install_windows_Image_10.png)

---

### 컨테이너 제거하기

```s
$ docker ps -a
# get container ID
$ docker rm 
```

![이미지](Docker_install_windows_Image_11.png)

---

### 이미지 목록 확인

```s
$ docker images
```

![이미지](Docker_install_windows_Image_12.png)

---

### 이미지 다운로드하기

```s
$ docker pull ubuntu:14.04
```

![이미지](Docker_install_windows_Image_13.png)

---

### 이미지 삭제하기

```s
$ docker rmi ubuntu:14.04
```

---

### 또 다른 방법(GUI 사용)

![이미지](Docker_install_windows_Image_15.png)

> Kiternatic 다운로드 후 실행

![이미지](Docker_install_windows_Image_16.png)

> Kiternatic를 통해서도 컨테이너를 실행할 수 있다.