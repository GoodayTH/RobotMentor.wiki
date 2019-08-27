* [유투부](https://www.youtube.com/watch?v=EHaDMTjCh5s&list=PLVNY1HnUlO26Igldy2Q6Nb2LZbpQWTyle&index=11)

```python
data_list = [{'yyyy-mm-dd': '2000-06-27'},
            {'yyyy-mm-dd': '2002-09-24'},
            {'yyyy-mm-dd': '2005-12-20'}]

df = pd.DataFrame(data_list, columns = ['yyyy-mm-dd'])
```

```python
def extract_year(column):
    return column.split("-")[0]
```

```python
df['year'] = df['yyyy-mm-dd'].apply(extract_year)
```

```python
def get_age(year, current_year):
    return current_year - int(year)
```

```python
df['age'] = df['year'].apply(get_age, current_year=2018)
```

> 매개변수 넣기

```python
def get_introduce(age, prefix, suffix):
    return prefix + str(age) + suffix
```

```python
df['introduce'] = df['age'].apply(get_introduce, prefix="I am", suffix" years old")
```

> 여러개의 매개변수 넣기 - 1

```python
def get_introduce2(row):
    return "I was born in " + str(row.year) + " my age is " + str(row.age)
```

```python
df.introduce = df.apply(get_introduce2, axis = 1)
```

> 여러개의 매개변수 넣기 - 2