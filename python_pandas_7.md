* [유투부](https://www.youtube.com/watch?v=vuSU8Z-PD6M&list=PLVNY1HnUlO26Igldy2Q6Nb2LZbpQWTyle&index=7)


```python
import pandas as pd

friends = [{'name': 'John', 'age': 15, 'job': 'student'},
            {'name': 'Ben', 'age': 25, 'job': 'delveloper'},
            {'name': 'Jenny', 'age': 30, 'job': 'teacher'}]

df = pd.DataFrame(friends, columns = ['name', 'age', 'job'])
```

```python
df['salary'] = 0
```

> 새로운 열을 추가

```python
import numpy as np

df['salary'] = np.where(df['job'] != 'student', 'yes', 'no')
```

> `job`이 `student`면 `salary`가 `no`로 표기

```python
friends = [{'name': 'John', 'midtern': 95, 'final': 85},
            {'name': 'Ben', 'midtern': 85, 'final': 80},
            {'name': 'Jenny', 'midtern': 30, 'final': 10}]

df = pd.DataFrame(friends, columns = ['name', 'midtern', 'final'])
```

```python
df['total'] = df['midtern'] + df['final']
```

> `total`이라는 새로운 열을 추가하고 연산을 한다.

```python
df['average'] = df['total'] / 2
```

```python
grades = []

for row in df['average']:
    if row >= 90:
        grades.append('A')
    elif row >= 80:
        grades.append('B')
    else:
        grades.append('F')

df['grade'] = grade
```

> 리스트롤 통해서 학점주기

```python
def pass_or_fail(row):
    if row != 'F':
        return "Pass"
    else :
        return "Fail"
```

```python
df.grade = df.grade.apply(pass_or_fail)
```

> 함수도 적용이 가능하다.

```python
data_list = [
    {
        'yyyy-mm-dd' : '2000-06-27'
    }.
    {
        'yyyy-mm-dd' : '2007-10-27'
    }
]

df = pd.DataFrame(data_list, columns = ['yyyy-mm-dd'])
```

```python
def extrack_year(row):
    return row.split('-')[0]
```

```python
df['year'] = df['yyyy-mm-dd'].apply(extrack_year)
```

> 데이터를 특정 기준으로 파싱이 가능하다.

```python
friends = [{'name': 'John', 'midtern': 95, 'final': 85},
            {'name': 'Ben', 'midtern': 85, 'final': 80},
            {'name': 'Jenny', 'midtern': 30, 'final': 10}]

df = pd.DataFrame(friends, columns = ['name', 'midtern', 'final'])
```

```python
df2 = pd.DataFrame([
    ['Ben', 50, 50]
], columns = ['name', 'midterm', 'final'])
```

> 새로운 df2 Dataframe을 생성

```python
df.append(df2, ignore_index = True)
```

> df, df2를 합친다.