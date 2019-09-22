### 프로젝트 정보

* 제작시작일 : 19.09.20
* 제작종료일 : 19.09.22
* 언어 : Python3.7
* IDE : Pycharm2019.01.01(Community)
* 라이브러리 : PyQt5 
* GitHub 주소 : https://github.com/GoodayTH/python_tcp_udp_parse

---

### 프로젝트 계획

![이미지](python_TCP_IP_Parse_Image.png)

> 다음 세 가지 기능을 추가할 예정
>
> 1. 파싱문자를 지정하면 파싱할 문자가 몇 개인지 출력
>
> 2. 교체문자를 지정하면 파싱문자를 교체문자로 변경
>
> 3. 파싱데이터는 파싱문자 뒤 3글자를 출력해준다.

> 프로젝트는 [Python TCP/UDP/WEB tools](https://github.com/GoodayTH/tcp_udp_web_tools-pyqt5)프로젝트를 기반으로 만든다.

---

### 핵심코드

> 체크박스, 라인에디트 넣기

```python
# tcp_udp_web_ui.py
def __init__(self, num):
    # ...
    # CheckBox
    self.lineEdit_parse = QtWidgets.QLineEdit()
    self.parse_checkbox = QCheckBox()
    # ...

def layout_ui(self):
    # ...
    self.h_box_5.addWidget(self.lineEdit_parse)
    self.h_box_5.addWidget(self.parse_checkbox)
    # ...

def ui_translate(self):
    # ...
    self.parse_checkbox.setText(self._translate("TCP-UDP", "문자열파싱"))
```

> 특정 문자열 파싱(갯수 카운트) 방법

```python
# tcp_logit.py
for client, address in self.client_socket_list:
    try:
        recv_msg = client.recv(1024)
    except Exception as ret:
        pass
    else:
        if recv_msg:
            msg = recv_msg.decode('utf-8')
            # msg = '来自IP:{}端口:{}:\n{}\n'.format(address[0], address[1], msg)
            if self.parse_checkbox.isChecked() == True:
                msg = 'Target IP:{}Port:{}:\n{}\n문자열[{}]의 개수{}\n'.format(address[0], address[1], msg,self.lineEdit_parse.text(),msg.count(self.lineEdit_parse.text()))
            else:
                msg = 'Target IP:{}Port:{}:\n{}\n'.format(address[0], address[1], msg)
            self.signal_write_msg.emit(msg)
```

> 특정 문자열 교체

```python
recv_msg = self.tcp_socket.recv(1024)
if recv_msg:
    msg = recv_msg.decode('utf-8')
    if self.parse_checkbox.isChecked() == True:
        if self.change_checkbox.isChecked() == True:
            count = msg.count(self.lineEdit_parse.text())
            msg_change = msg.replace(self.lineEdit_parse.text(), self.lineEdit_change.text(), count)
            msg = 'Target IP:{}Port:{}:\nReceived msg:{}\n문자열[{}]의 개수{}\nchanged msg:{}\n'.format(
                address[0], address[1],
                msg, self.lineEdit_parse.text(),
                msg.count(self.lineEdit_parse.text()),
                msg_change)
```