### 빌드 환경

* OS : Windows10
* Virtual Machine : Oracle VM VirtualBox 6.0.14
* VM OS : Ubuntu 18.04
* VM 빌드시스템 : g++

---

### 목차

* [Windows10 to Linux SSH 접속](#Windows10-to-Linux-SSH-접속)
* [Oracle VM 공유폴더 권한설정](#Oracle-VM-공유폴더-권한설정)
* [Visual Stuio Code에서 SSH 접속](#Visual-Stuio-Code에서-SSH-접속)

---

### Windows10 to Linux SSH 접속

> 우선 puttygen에서 public, private key를 생성한다.
>
> > * public은 Linux에 넣을 key이고
> > * private은 Windows에서 관리할 key이다.

#### Linux에서 할 일 (on Linux)

```s
# on Linux
$ sudo apt-get install ssh
```

> 매번 아이디/비번적기 귀찮으니 key를 만들자.

```s
# on Linux
$ mkdir .ssh
$ gedit .ssh/authorized_keys
```

> authorized_keys에 publickey를 넣어야하는데 어디서부터 어디까지 넣을지가 참 헷갈린다.
>
> 작성양식은 ssh-rsa <public key 쭈욱> 단, 줄넘김을 다 제외하고 넣어야한다.
>
> 또한 public key파일의 ---- BEGIN SSH2 PUBLIC KEY ----, ---- END SSH2 PUBLIC KEY ----, Comment: "rsa-key-20191201"는 모두 제외해야한다.

#### Windows에서 할 일(on Windows)

![이미지](SSH_Linux_build_on_Windows10_Image_1.png)

> 접속할 id를 미리입력해 둔다.

![이미지](SSH_Linux_build_on_Windows10_Image_2.png)

> pirvate key를 넣는다.

> * [참고사이트1](https://extrememanual.net/26803)
> * [참고사이트2](https://stove99.tistory.com/m/172)

---

### Oracle VM 공유폴더 권한설정

```s
# on Linux
$ sudo gpasswd -a <사용자명> vboxsf
```

![이미지](SSH_Linux_build_on_Windows10_Image_4.png)

> 읽기 권한 푸는거 잊지말기

> * [참고사이트1](https://extrememanual.net/10063)

---

### Visual Stuio Code에서 SSH 접속

```s
# on Windows VS Code
$ ssh user@host
```

![이미지](SSH_Linux_build_on_Windows10_Image_3.png)

> * [참고사이트1](https://lofty87.tistory.com/82)

