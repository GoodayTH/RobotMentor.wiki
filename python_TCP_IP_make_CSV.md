### 프로젝트 정보

* 제작시작일 : 19.09.22
* 제작종료일 : 19.09.22
* 언어 : Python3.7
* IDE : Pycharm2019.01.01(Community)
* 라이브러리 : PyQt5, random, pandas
* GitHub 주소 : https://github.com/GoodayTH/python_TCP_UDP_make_csv

---

### 프로젝트 계획

> TCP 서버에서 랜덤 데이터를 보내고 클라이언트에서 CSV로 저장한다. (간단해서 그림은 생략함)

> 프로젝트는 [Python realtime graph](https://github.com/GoodayTH/python_tcp_udp_realtime_graph)프로젝트를 기반으로 만든다.

---

### 핵심코드

```python
    self.make_csv_list = list()
    self.csv_cnt_list = list()
    self.csv_cnt = 0


def tcp_make_csv(self):
    self.csv_list = OrderedDict(
        [
            ('num', self.csv_cnt_list),
            ('data', self.make_csv_list)
        ]
    )


    df = pd.DataFrame.from_dict(self.csv_list)
    df.to_csv('test_make_csv.csv', index=True, header=True)
```