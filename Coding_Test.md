### 준비사이트

> * [해커랭크](https://www.hackerrank.com)

---

### 기본코드

> input이 아래와 같음
>
> 5 6 7
> 3 6 10

```c
#include <bits/stdc++.h>

using namespace std;

int main() {
    vector<int> a_triplet(3);
    vector<int> b_triplet(3);

    for(int i = 0; i < 3; i++) {
        cin >> a_triplet[i];
    }

    for(int i = 0; i < 3; i++) {
        cin >> b_triplet[i];
    }
}
```

> `cin`은 스페이스바 단위로 받을 수 있음.

---

### Sort 사용하기

> 5개의 상수가 주어지면 가장큰 하나의 값, 가장작은 하나의 값을 제외한 나머지 모두 더하기


```c
#include <cmath>
#include <cstdio>
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;


int main() {
    /* Enter your code here. Read input from STDIN. Print output to STDOUT */ 
    long long a[5];
    long long sum = 0;
    for(int i = 0; i < 5; i++){
        cin >> a[i];
        sum += a[i];
    }
    
    sort(a, a+5);
    cout << sum - a[4] << " " << sum - a[0] << endl;
    return 0;
}
```