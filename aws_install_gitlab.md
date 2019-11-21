* [참고사이트](https://jeongchul.tistory.com/620)
* [ec2 가격계산](https://calculator.s3.amazonaws.com/index.html)

---

### 목차

* [AWS 가입](#AWS-가입)
* [인스턴스 생성](#인스턴스-생성)
* [인스턴스 접속(on Windows)](#인스턴스-접속(on-Windows))
* [인스턴스 접속(on Linux)](#인스턴스-접속(on-Linux))
* [Gitlab설치](#Gitlab설치)
* [서버사용이유](#서버사용이유)

---

### AWS 가입

> 쉽기에 생략
>
> e-mail, 카드번호 등을 입력해서 쉽게 가입가능

---

### 인스턴스 생성

> 인스턴스는 하나의 PC라고 생각하자.

![이미지](aws_install_gitlab_Image_01.png)

> 현재(19.11.21)기준 요금이 가장 저렴한 버지니아를 선택 후 인스턴스 시작 버튼 누른다.

![이미지](aws_install_gitlab_Image_02.png)

> 사용할 수 있는 인스턴스가 아주 많은데 그 중 ubuntu 18.04를 선택한다.

![이미지](aws_install_gitlab_Image_03.png)

> 인스턴스의 유형은 t2.medium으로 했다.
>
> t2.micro가 무료이지만... gitlab서버를 돌리기 위해서는 어느 정도의 성능이 필요하다.

> * [ec2 요금참조](https://aws.amazon.com/ko/ec2/pricing/on-demand/)

![이미지](aws_install_gitlab_Image_04.png)

> 대략 시간당 저 정도 금액이 나오는데 서버를 꺼두면 요금이 나오지 않으니... 크게 생각하지 않아도 될 듯!

![이미지](aws_install_gitlab_Image_05.png)

> 여기서는 크게 만질 부분이 없다. 넘어간다.

![이미지](aws_install_gitlab_Image_06.png)

> 필요 용량을 기입한다.
>
> 참고로 용량별 요금이 부과되니 아래를 참조

> * [EBS 요금참조](https://aws.amazon.com/ko/ebs/pricing/)

![이미지](aws_install_gitlab_Image_07.png)

> 다음은 태그 인데 태그도 추가할게 없기에 생략

![이미지](aws_install_gitlab_Image_08.png)

> gitlab 서버에서 사용할 포트를 열어둔다.

![이미지](aws_install_gitlab_Image_09.png)

> 마지막으로 키 페어를 생성하라고 하는데 새 키 페어로 생성(.pem 파일이 다운로드 된다. 서버 엑세스를 위해서 꼭 필요하기에 잘 간직한다.)

![이미지](aws_install_gitlab_Image_10.png)

> 인스턴스 생성 완료

---

### 인스턴스 접속(on Windows)

> 윈도우의 인스턴스 접속이 putty를 사용해야하기에 조금 귀찮다.
>
> [putty 다운로드](https://www.putty.org/) 에서 우선 putty를 다운로드한다.

> puttygen을 실행한다.

![이미지](aws_install_gitlab_Image_12.png)

> RSA에 두고 Load를 누른다.

![이미지](aws_install_gitlab_Image_13.png)

> All File에 두고 자신의 인스턴스의 .pem을 선택한다.
>
> Save private key를 선택 후 저장한다. (확장자는 *.ppk로 하자.)

> putty를 실행한다.

![이미지](aws_install_gitlab_Image_14.png)

> SSH -> Auth에서 자신의 private key를 선택한다.
>
> 접속시 ubuntu@<DNS> 로 접속한다.

![이미지](aws_install_gitlab_Image_15.png)

---

### 인스턴스 접속(on Linux)

> 리눅스에서 접속은 쉽다.

```s
$ chmod 400 *.pem
# *.pem 파일의 권한을 변경
$ ssh -i "*.pem" ubuntu@<인스턴스 퍼블릭 DNS>
# 참고로 이 설명은 인스턴스를 우클릭 후 인스턴스에 연결을 눌러 다시 확인할 수 있다.
```

![이미지](aws_install_gitlab_Image_11.png)

---

### Gitlab설치

> 참고로 아래 설치방법은 [Gitlab 공식서버](https://about.gitlab.com/install/#ubuntu)에서도 확인할 수 있다.

```s
$ sudo apt update
$ sudo apt install -y curl openssh-server ca-certificates
$ curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.deb.sh | sudo bash
$ sudo EXTERNAL_URL="<DNS>:8899" apt-get install gitlab-ee
```

> 다음 화면이 나오면 설치 완료

![이미지](aws_install_gitlab_Image_16.png)

> 접속해본다.
>
> 주소 : <DNS>:8899

![이미지](aws_install_gitlab_Image_17.png)

---

### 서버사용이유

![이미지](aws_install_gitlab_Image_18.png)

> 서버를 중지 상태로 둔다.
>
> 종료하면 서버가 사라지니 주의!