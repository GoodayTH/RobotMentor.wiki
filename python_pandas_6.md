* [유투부](https://www.youtube.com/watch?v=vcjoWVAwFBc&list=PLVNY1HnUlO26Igldy2Q6Nb2LZbpQWTyle&index=5)

```python
import pandas as pd

friends = [{'age': 15, 'job': 'student'},
            {'age': 25, 'job': 'delveloper'},
            {'age': 30, 'job': 'teacher'}]

df = pd.DataFrame(friends, index = ['John', 'Jenny', 'Nate'], columns = ['age', 'job'])
```

> `['John', 'Jenny', 'Nate']`이 행이 되고
>
> `['age', 'job']`이 열이 된다.

```python
df.drop(['John', 'Nate'])
# df.drop(['John', 'Nate'], inplace = True)
```

> `['John', 'Nate']` 행을 제거한다.
>
> `inplace = True` 옵션은 df에 바로 값을 대입하는 옵션 `df = df.drop(['John', 'Nate'])`과 동일하다.

```python
friends = [{'name': 'John', 'age': 15, 'job': 'student'},
            {'name': 'Ben', 'age': 25, 'job': 'delveloper'},
            {'name': 'Jenny', 'age': 30, 'job': 'teacher'}]

df = pd.DataFrame(friends, columns = ['name', 'age', 'job'])
```

> 이렇게 dataframe을 생성하면 행의 index는 숫자가 들어간다.

```python
df = df.drop.(df.index[[0, 2]])
```

> 동일하게 `['John', 'Nate']` 행을 제거한다.


```python
df = df[df.age > 20]
```

> 조건에 따라서 행을 제거한다.

```python
df = df.drop('age', axis = 1)
```

> 열을 제거한다.