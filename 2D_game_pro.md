### 프로젝트 빌드 및 라이브러리 설치

* [빌드 및 라이브러리 설치](2D_game_build)

---

### 구현

* [회전하는 별 구현](2D_game_Rotate_Star)
* [상속으로 깔끔한 코드 구현](2D_game_Inherit)
* [Factory Pattern 적용해보기](2D_game_Factory) : 객체를 만드는 클래스를 만들어버려서 #include의 중복을 막고 사용자에게 객체가 생성되는 부분을 감춘다.
* [Command Pattern 적용해보기](2D_game_Command) : 명령자체를 객체로 만들어버리자. 예를 들어 키보드 입력을 명령으로 취급한다면 하나의 객체로 모든 키보드를 처리할 수 있다.
* [Singleton Pattern 적용해보기](2D_game_singleton) : 어떤 프로젝트에서 인스턴스를 단 하나만 유지한다. 여기서 주목해야할 점은 Singleton Pattern을 어떻게 쓴지가 더 중요! SingletonPatternClass::Fn_Getinstance()의 방법으로 사용한다.