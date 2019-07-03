아래와 같은 출력이 가능!

> ```c
> int i = 1;
> double d = 2.0;
> float f = 3.0;
> long l = 4;
> char c = 'f';
> char string[] = "string";
> cout << i << endl << d << endl << f << endl << l << endl << c << endl << string << endl;
> ```
> 결과 : 
> 1
> 2
> 3
> 4
> f
> string

---

### cout 추가 기능 정리

```c
// C
int num = 10;
printf("%~~) // 표기가 어렵다.

// C++
int num = 10;
cout << showbase << hex << num << endl;
// showbase : 다음 진수를 표현
// hex : 16진수
```

---

```c
cout << showpos << number;      // +123 -> pos는 positive의 약자
cout << noshowpos << number;    // 123

cout << dec << number;          // 10진
cout << hex << number;          // 16진
cout << oct << number;          // 8진
```

---

```c
cout << uppercase << hex << number;     // 대문자로
cout << nouppercase << hex << number;

cout << showbase << hex << number;      // showbase : 몇진법인지 표현해 달라 -> 0x7b
cout << noshowbase << hex << number;
```

---

```c
cout << setw(6) << Left << number;         // 6글자 들어갈수 있게 세팅 후 왼쪽정렬
cout << setw(6) << internal << number;      // 부호는 왼쪽 숫자는 오른쪽 정렬
cout << setw(6) << right << numer;
```

---

```c
cout << noshowpoint << decimal1 << " " << decimal2;     // 100 100.12 소수점아래가 없다면, 보여주지말라
cout << showpoint << decial1 << " " << decimal2;        // 무조건 소수점 표현
```

---

```c
cout << fixed << number;        // 123.45678
cout << scientific << number;   // 1.234567E+02
```

---

```c
cout << boolalpha << bReady;        // bReady가 true라면 true출력
cout << noboolalpha << bRead;       // 1
```

---

여기서부터는 `#include <iomaip>`을 해야지 사용가능

```c
cout << setw(5) << number;
cout << setfill('*') << setw(5) << number;      // **123 -> 빈공간을 채운다.
cout << setprecision(7) << number;              // 123.4568 -> 소수점을 몇자리까지 표현해 줄지 결정한다.
```