* [유투부](https://www.youtube.com/watch?v=vcjoWVAwFBc&list=PLVNY1HnUlO26Igldy2Q6Nb2LZbpQWTyle&index=5)

---

```python
import pandas as pd

friend_list = [
    ['name', ['John', 'Jenny', 'Nate']],
    ['age', [20, 30, 30]],
    ['job', ['student', 'developer', 'teacher']]
]

df = pd.DataFrame.from_items(friend_list)
```

> 특정 행만 뽑아보자.

```python
df[1:3]
# df = df[1:3]
# 값을 대입할 수 있다.
```

```python
df.loc[[0, 2]]
# John, Nate만 출력이 된다.
```

```python
df[df.age > 25]
# 조건을 걸 수 있다.
```

```python
df[(df.age>25)&df.name=='Nate']
```

```python
friend_list = [
    ['John', 20, 'student'],
    ['Jenny', 30, 'developer'],
    ['Nate', 30, 'reacher']
]

df = pd.DataFrame.from_records(friend_list)
```

> 열의 index로 분류해보자.

```python
df.iloc[:, 0:2]
# 0번 1번 열만 출력한다.
```

> 열의 이름으로 분류해보자.

```python
df = pd.read_csv('<csv_file>', header=None, names=['name', 'age', 'job'])

df_filtered = df[['name', 'age']]
```

```python
df.filter(items=['age', 'job'])
```

```python
df.filter(like='a', axis=1)
df.filter(regex='b$', axis=1)
# b로 끝나는 녀석
```