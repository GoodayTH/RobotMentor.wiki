* 초기화 리스트
    * 멤버 변수를 대입 없이 초기화
    * 상수나 참조 변수도 초기화 가능
> ```c
> // Example
> class X {
>       const int mNameSize;
>       AnotherClass& mAnother;
>       X(AnotherClass& another) :
>           mNameSize(20),
>           mAnother(another) {}
> }
>
> // 틀린예를 보자
> class X {
>       const int mNameSize;
>       AnotherClass& mAnother;
>       X(AnotherClass& another){
>           mNameSize = 20;     // Error 
>           mAnother = another; // Error
>   }
> }
> ```