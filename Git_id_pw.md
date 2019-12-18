### id

```s
$ git config --global user.name "name"
$ git config --global user.email "email"
```

---

### pw

> 인증을 캐시에 저장

```s
$ git config credential.helper store
```

> 패스워드 입력 후 캐시정보를 저장(timeout을 막음)

```s
$ git config --global credential.helper 'cache --timeout 7200'
```
