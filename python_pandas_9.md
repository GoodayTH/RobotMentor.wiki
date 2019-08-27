* [유투부](https://www.youtube.com/watch?v=p6qEgqjv-H4&list=PLVNY1HnUlO26Igldy2Q6Nb2LZbpQWTyle&index=9)

```python
import pandas as pd

student_list = [{'name': 'John', 'major': "Computer Science", 'sex': "male"},
                {'name': 'Nate', 'major': "Computer Science", 'sex': "male"},
                {'name': 'Edward', 'major': "Computer Science", 'sex': "male"},
                {'name': 'Zara', 'major': "Psychology", 'sex': "female"},
                {'name': 'John', 'major': "Computer Science", 'sex': "male"}]

df = pd.DataFrame(student_list, columns = ['name', 'major', 'sex'])
```

```python
df.duplicated()
```

> 어디서 중복된 값이 존재하는지 표시

```python
df.drop_duplicates()
```

> 중복된 데이터는 제거

```python
df.duplicated(['name'])
```

> `name`열에 중복이 있을경우 표시

```python
df.drop_duplicates(['name'], keep='first'#'last')
```

> `name`열에 중복이 있을경우 제거