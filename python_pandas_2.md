* [유투부](https://www.youtube.com/watch?v=f7rJEQy9yd0&list=PLVNY1HnUlO26Igldy2Q6Nb2LZbpQWTyle&index=3)

---

> 데이터 불러오기

```python
import pandas as pd

df = pd.read_csv('<csv file>')
# csv file이 아니더라도 데이터 형식만 같다면 동일하게 txt파일도 불러올 수 있음.
```

---

> 만약 데이터의 구분 단위가 ','가 아닌 다른 문자라면

```python
df = pd.read_csv('<csv file>', delimiter='\t\)
# tab을 예실 들었음.
```

---

> 만약 데이터의 헤더가 없으면 첫번째 데이터를 데이터 헤더로 잡는다
>
> 방지하기 위한 방법

``` python
df = pd.read_csv('<csv_file>', header=None)
```

---

> 헤더를 넣는 방법은

```python
df.columns = ['<h1>','<h2>','<h3>']
# Or
df = pd.read_csv('<csv_file>', header=None, names=['<h1>','<h2>','<h3>'])
```