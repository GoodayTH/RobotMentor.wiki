* [유투부](https://www.youtube.com/watch?v=f7rJEQy9yd0&list=PLVNY1HnUlO26Igldy2Q6Nb2LZbpQWTyle&index=3)

---

```python
import pandas as pd

friend_dict_list = [
    {'name' : 'Jogn', 'age' : 25, 'job': 'student'},
    {'name' : 'Nate', 'age' : 30, 'job': 'teacher'}
]

df = pd.DataFrame(friend_dict_list)
# 이렇게 만들면 열의 순서가 섞이게 된다.

df = df[['name', 'age', 'job']]
# 순서를 다시 잡는다.
```

> 더 쉬운 방법은 없나?

```python
from collections import OrderedDict

friend_ordered_dict = OrderedDict(
    [
        ('name', ['John', 'Nate']),
        ('age', [25, 30]),
        ('job', ['student', 'teacher'])
    ]
)

df = pd.DataFrame.from_dict(friend_ordered_dict)
# 데이터 순서는 섞이지 않는다.
```

---

> list를 이용하여 만들어보자.

```python
friend_list = [
    ['Jogn', 20, 'student'],
    ['Nate', 30, 'teacher']
]

column_name = ['name', 'age', 'job']

df = pd.DataFrame.from_records(friend_list, columns = column_name)
```

> 이렇게도 가능하다.

```python
friend_list = [
    ['name', ['Jogn', 'Nate']],
    ['age', [20, 30]],
    ['job', ['student', 'teacher']]
]

df = pd.DataFrame.from_items()
```