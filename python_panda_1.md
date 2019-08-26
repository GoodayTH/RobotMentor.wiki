* [유투부](https://www.youtube.com/watch?v=pFXipjh0ghw&list=PLVNY1HnUlO26Igldy2Q6Nb2LZbpQWTyle)

---

> csv파일을 읽는 방법

```python
import pandas as pd

data_frame = pd.read_csv('<csv file>')

data_frame
```

> csv파일을 읽어오면 하나의 dataframe이 되고 각 열은 Series가 된다.
>
> 결국 dataframe은 여러 Series의 집합이라 볼 수 있다.

```python
print(type(data_frame))
# pandas.core.dataframe

print(type(data_frame.name))
# pandas.core.series.Series
```

> head, tail 함수

```python
data_frame.head(3)
# 상위 3열 출력

data_frame.tail(3)
# 하위 3열 출력
```

> Series나 Dataframe을 내가 만들어보자.

```python
s1 = pd.core.series.Series([1, 2, 3])
s2 = pd.core.series.Series(['one', 'two', 'three'])

pd.DataFrame(data=(num=s1, word=s2))
```