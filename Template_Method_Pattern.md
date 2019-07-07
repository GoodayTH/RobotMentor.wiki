### 정의

> 템플릿 메소드 : 일정한 프로세스를 가진 요구사항을 템플릿 메소드 패턴을 이용하여 구현할 수 있다.
> 
> 알고리즘의 구조를 메소드에 정의 하고 하위 클래스에서 알고리즘 구조의 변경없이 알고리즘을 재정의 하는 패턴

> 언제쓰나?
> 
> 1. 구현하는 알고리즘이 일정한 프로세스가 있다.
> 2. 구현하는 알고리즘이 변경 가능성이 있다.

> 어떤 단계로 나누어저 있는가?
> 
> 1. 알고리즘을 여러 단계로 나눈다.
> 2. 나눠진 알고리즘의 단계를 메소드로 선언한다.
> 3. 알고리즘을 수행할 템플릿 메소드를 만든다.
> 4. 하위 클래스에서 나눠진 메소드들을 구현한다.

---

### 예시로 설명

> 역시 어렵다.. 코드로 보는게 정확

> 요구사항
> 
> 1. 신작 게임의 접속을 구현해주세요
> 2. 유저가 게임접속시 다음을 고려합니다.
> 3. 보안 과정 : 보안 관련 부분을 처리
> 4. 인증 과정 : user name 과 password가 일치하는지 확인
> 5. 권한 과정 : 접속자가 유로 회원인지 무료회원인지 게임 마스터 인지 확인
> 6. 접속 과정 : 접속자에게 커넥션 정보를 넘겨준다.

```c
// 나눠진 알고리즘의 단계를 메소드로 선언
class AbstGameConnectHelper {
protected:    // 알고리즘이 외부에 노출되면 안되기에 protected(하위클래스 재선언가능하게함으로)로 선언(private과 다름!)
    virtual string doSecurity(string st);
    virtual bool authentication(string id, string password);
    virtual int authorization(string userName);
    virtual string connection(string info);

public:
    string requestConnection(string str);
}

string AbstGameConnectHelper::requestConnection(string str)
{
    // 보안 작업
    string decodedInfo = doSecurity(str);
    // id, password를 받음
    // id, password는 decoedInfo에서 파싱한다고 가정한다.

    // 인증 작업
    if(!authentication(id, password)) {
        // Error
    }

    // 권한 과정
    int i = authorization(id);
    switch(i) {
        case 1: // 게임마스터
        break;
        case 2: // 유저
        break;

        default;
        break;
    }

    return connection(decodedInfo);
}
```

```c
//구현작업

class DefaultGameConnectHelper : public AbstGameConnectHelper{
    // 여기서 실제 구현을 실시
protected:
    string doSecurity(string st);
    bool authentication(string id, string password);
    int authorization(string userName);
    string connection(string info);
}
```


```c
int main() {
    AbstGameConnectHelper helper = new DefaultGameConnectHelper();

    helper->requestConnection("아이디 암호 등 접속 정보");
    // 여기서 주목해야 할 점은 doSecurity, authentication, authorization, connection에는 직접 접근이 불가능 하다는 점이다.
}
```

```c
// 추가 DefaultGameConnectHelper2로 변경한다면?

int main() {
    AbstGameConnectHelper helper = new DefaultGameConnectHelper2();
    // 간단하게 DefaultGameConnectHelper2로 변경

    helper->requestConnection("아이디 암호 등 접속 정보");
}
```