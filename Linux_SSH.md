* [참고사이트](https://opentutorials.org/module/432/3742)

---

### SSH Key는 언제 사용하나?

* 비밀번호 보다 높은 수준의 보안을 필요
* 로그인 없이 자동으로 서버에 접속

---

### SSH Key의 종류

* Private Key : SSH Client가 보유하는 Key
* Public Key : SSH Server가 설치된 PC에 탑재되어야 할 Key

---

### SSH Key 만들기

```s
$ ssh-keygen -t rsa
```

> 다음의 key가 생성된다.

> * id_rsa : private key
> * id_rsa.pub : public key
> * authorized_keys : SSH Server .ssh 디렉토리 아래에 위치 id_rsa.pub의 값을 저장

---

### 공개키 서버 설정

```s
$ cat .ssh/id_rsa.pub >> .ssh/authorized_keys
```

---

### 접속하기

```s
$ ssh 사용자ID@서버 -i .ssh/id_rsa
```