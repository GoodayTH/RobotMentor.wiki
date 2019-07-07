### 정의 

> 생산 비용이 높은 인스턴스를 복사를 통해서 쉽게 생성 할 수 있도록 하는 패턴

> 생산 비용이 높은 인스턴스? : 
> 1. 종류가 너무 많아서 클래스로 정리되지 않는 경우
> 2. 클래스로부터 인스턴스 생성이 어려운 경우

> 역시 너무 어렵군 .. 코드로 보자

---

### 예시로 설명

> 요구사항 :
> 
> 일러스트레이터와 같은 그림 그리기 툴을 개발 중 입니다. 어떤 모양(shape)를 그릴 수 있도록 하고 복사 붙여넣기 기능을 구현해주세요.


```c
class Shape {
private:
    string id;
public:
    void setId(string id) {
        this->id = id;
    }
    string getId() {
        return id;
    }
    virtual Shape* clone();
};

class Circle : public Shape {
private:
    int x, y, r;
public:
    Circle(int x, int y, int r) {
        this->x = x;
        this->y = y;
        this->r = r;
    }
    int getX() {
        return x;
    }
    int getY() {
        return y;
    }
    int getR() {
        return r;
    }
    void setX(int x) {
        this->x = x;
    }
    void setY(int y) {
        this->y = y;
    }
    void setR(int r) {
        this->r = r;
    }

    Circle clone(){
        return new Circle(x, y, z);
    }
};
```

```c
int main() {
    Circle * circle1 = new Circle();

    // 다음과 같은 방법으로 간단하게 오브젝트 복사가 가능
    Circle * circle2 = circle->clone();
}
```

---

### 참고사이트

* [유투부1](https://www.youtube.com/watch?v=oWsS67joKJA&t=0s&index=7&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII)<br>
* [유투부2](https://www.youtube.com/watch?v=GA3Oibn4zsg&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII&index=7)<br>