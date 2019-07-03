> ```c
> struct Vector
> {
>    int X;
>    int Y;
>    int z;
> }
> bool TryDivide(Vector& a, Vector& b, Vector& c);
> // 어디가 출력형인지모르겠음... 코딩표준이 필요하다.
> ```
> 다음과 같은 코딩표준을 정의한다.<br>
> * 읽기전용 매개변수는 상수 참조<br>
> * 출력결과용 매개변수는 포인터<br>
> ```c
> TryDivide(&a, b, c);// 이런식을 원한다.
> bool TryDivide(Vector* result, const Vector& b, const Vector& c);
> ```