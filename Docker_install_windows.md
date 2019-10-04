* [참고사이트 - 이론](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)
* [참고사이트 - 설치 및 실행](https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html)
* [참고사이트 - 이미지를 만들고 배포](https://subicura.com/2017/02/10/docker-guide-for-beginners-create-image-and-deploy.html)

---

### 목차

* [Docker windows 설치](#Docker-windows-설치)
* [Docker ubuntu 16.04 container 올리기](#Docker-ubuntu-16.04-container-올리기)
* [컨테이너 목록 확인하기](#컨테이너-목록-확인하기)
* [컨테이너 중지하기](#컨테이너-중지하기)
* [컨테이너 제거하기](#컨테이너-제거하기)
* [이미지 목록 확인](#이미지-목록-확인)
* [이미지 다운로드하기](#이미지-다운로드하기)
* [이미지 삭제하기](#이미지-삭제하기)
* [컨테이너 업데이트](#컨테이너-업데이트)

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

![이미지](Docker_install_windows_Image_06.png)

---

### 컨테이너 목록 확인하기

```s
$ docker ps -a
```

![이미지](Docker_install_windows_Image_07.png)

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

### 컨테이너 업데이트

---

### 