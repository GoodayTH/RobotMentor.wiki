* [참고사이트](http://noota.tistory.com/entry/%EB%B2%84%EC%B6%94%EC%96%BC%EB%B0%95%EC%8A%A4VirtualBox-%EA%B3%B5%EC%9C%A0%ED%8F%B4%EB%8D%94-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0-HostWindows-GuestUbuntuLinux)

---

### 리눅스 VirtualBox 공유 폴더 접근하기

```s
$ sudo mkdir ~/mnt/share
$ sudo mount -t vboxsf <공유폴더명> ~/mnt/share
```

---

### 자동 마우트 시키기

```s
$ cd /etc/
$ sudo gedit ./rc.local
```

```s
$ mount -t vboxsf <공유폴더명> /home/<유저이름>/mnt/share
# 위를 추가
```

---

(참고) rc.local, .bashrc 차이점

### /etc/rc.local

> 모든 시스템 서비스(daemon)이 실행 된 이후 실행되는 파일

---

### /etc/.bashrc

> 전역 스크립트