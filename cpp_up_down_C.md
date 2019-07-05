UpDownCasting
===

업캐스팅 : 부모 클래스의 자료형으로 자식을 가리키는 것

```c

class Person {};
class Student : public Person {};

Person* p = new Student();

```

다운캐스팅 : 업캐스팅된 p의 자료형을 다시 자식 클래스 자료형으로 바꿔 주는 것.

```c

Student* s = (Student)p;

```

[참고사이트](http://simsimjae.tistory.com/192)<br>