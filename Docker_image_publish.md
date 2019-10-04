* [참고사이트](https://www.slideshare.net/pyrasis/docker-fordummies-44424016)
* [Dockerfile로 Wiki Page 생성](https://blog.nacyot.com/articles/2014-01-27-easy-deploy-with-docker/#toc-dockerfileqqqqqqqqqqqqqqqqqqqqqqqq)

---

### Dockerfile 작성하기

```s
FROM ubuntu:14.04                 # 어떤 이미지를 기반으로 할지 선택
MAINTAINER taehyung kim taehyeong77@naver.com           # 관리자 지정

RUN \                             # RUN을 통해 셀 스크립트 명령 설정
    apt-get update
    apt-get install -y <package>
    # chown -R ...

VOLUME ["/data", "/etc"]          # 호스트와 공유할 디렉터리 목록

WORKDIR /etc/${DIR}               # 다음 CMD에서 설정한 실행파일이 실행될 디렉터리

CMD ["${file}"]                   # 컨테이너가 시작되었을 때 실행할 실행 파일 또는 스크립트

EXPOSE \                          # 호스트와 연결할 포트 번호
    80
    443
```

---

### Dockerfile build

```s
$ docker build --tag ${container_name}:${tag_num}
$ docker images
```

---

### 이미지 실행

```s
$ docker run --name ${container_name} -d -p 80:80 -v ${hostDir}:${containerDir} ${image_name}
```

> * -d : 백그라운드 실행
> * -p : 포트포워딩
> * -v : 호스트의 디렉터리를 컨테이너의 디렉터리에 연결

---