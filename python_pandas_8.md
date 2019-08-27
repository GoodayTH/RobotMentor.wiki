* [유투부](https://www.youtube.com/watch?v=y1AM0CmgK7k&list=PLVNY1HnUlO26Igldy2Q6Nb2LZbpQWTyle&index=8)

---

```python
import pandas as pd

student_list = [{'name': 'John', 'major':"Computer Science", 'sex':"male"},
                # ...
]

df = pd.DataFrame(student_list, columns = ['name', 'major', 'sex'])
```

```python
groupby_major = df.groupby('major')

groupby_major.groups
```

> 각 데이터 별 몇개의 데이터가 있는지 보여준다.

```python
for name, group in groupby_major:
    print(name + " : " + str(len(group)))
    print(group)
```