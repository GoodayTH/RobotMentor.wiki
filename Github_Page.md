### 목차

* [글 작성하기](#글-작성하기)
* [카테고리 넣기](#카테고리-넣기)
* [Google Search 기능 넣기](#GoogleSearch)
* [댓글기능 추가](#댓글기능-추가)

---

### 글 작성하기

> _post에 다음과 같은 양식으로 글을 작성한다.

![이미지](Github_Page_Impage_01.png)

```shell
# 제목
2019-11-05-first-post.md
```

```shell
# 내용
---
title: "Welcome to Jekyll!"
date: 2017-10-20 08:26:28 -0400
categories: jekyll update
---
# 글
```

> 이렇게 작성하면 경로는 다음과 같아진다. /jekyll/update/first post
>
> 카테고리+글제목이 된다.

---

### 카테고리 넣기

> _data에 다음과 같은 양식으로 파일(navigation.yml)을 작성한다.
>
> 또한 [ui-text.yml](https://raw.githubusercontent.com/GoodayTH/goodayth.github.io/master/_data/ui-text.yml)역시 _data내부에 있어야한다.

```shell
# main links
main:
  - title: "블로그 방문하기"
    url: https://devinlife.com/
  - title: "윤동주"
    url: /categories/윤동주/
  - title: "Categories"
    url: /categories/
  - title: "Tags"
    url: /tags/
  - title: "About"
    url: /about/
```

---

* [참고사이트1](https://github.com/devinlife/devinlife.github.io)
> * [참고사이트1_](https://devinlife.com/)
> * [참고사이트1__](https://devinlife.com/year-archive/)
* [참고사이트2](https://dreamgonfly.github.io/2018/01/27/jekyll-remote-theme.html)

---

> [참고사이트2](https://dreamgonfly.github.io/2018/01/27/jekyll-remote-theme.html)를 주로 이용함.

---

### GoogleSearch

* [참고사이트](http://jinyongjeong.github.io/2017/01/13/blog_make_searched/) : 전반적 내용
* [참고사이트2](https://seongkyun.github.io/others/2018/12/31/google-search-enable_jekyll/) : 구글에 등록
* [참고사이트3](https://pyeongho.github.io/google-search) : 구글 검색되는지 확인

---

### 댓글기능 추가

* [참고사이트](https://inasie.github.io/it%EC%9D%BC%EB%B0%98/2/)
* [참고사이트2](https://devinlife.com/howto%20github%20pages/blog-disqus/) : post true 변경