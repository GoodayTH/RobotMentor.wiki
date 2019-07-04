cpp_foreach
===

### 배열에서 동작

```c
int scores[3] = {10, 20, 30};

for(int score : scores)
{
    std::cout << score << " " << std::endl;
}
```

---

### 컨테이너에서 동일하게 동작

```c
std::map<std::string, int> scoreMap;

scoreMap["Lulu"] = 10;
scoreMap["CoCo"] = 50;
scoreMap["Mocha"] = 100;

for(auto& score : scoreMap)
{
    std::cout << score.first << ": " << score.second << std::endl;
}
```

---

### 범위 기반(Range-Based) for 반복

* for 반복문을 더 간단하게 쓸 수 있음
* 이전 for반복보다 가독성이 더 높음
* STL컨테이너와 c스타일 배열 모두에서 작동함
* auto 키워드를 범위 기반 for에서 쓸 수 있음
* 컨테이너/배열을 역순회 할 순 없음

---

### 값으로 혹은 참조로

> score로 복사되기에 값의 변화가 없음

```c
std::map<std::string, int> scoreMap;

for(auto score : scoreMap)
{
    score.second -= 10;
    std::cout << score.first << ": " << score.second << std::endl;
}
```

> 값의 변화를 주고 싶다면 참조형으로 쓰자

```c
std::map<std::string, int> scoreMap;

for(auto& score : scoreMap)
{
    score.second -= 10;
    std::cout << score.first << ": " << score.second << std::endl;
}
```

