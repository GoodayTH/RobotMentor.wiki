### python

#### 내장 모듈

```python
import math
print(math.ceil(2.9))
print(math.floor(2.9))
print(math.sqrt(16))
```

```
# 실행결과
3
2
4.0
```

#### 모듈 작성 1

```python
# egoing.py
def a():
    return 'a'
def b():
    return 'b'
def c():
    return 'c'
```

```python
# k8805.py
def a():
    return 'B'
```

```python
from egoing import a as z
import k8805 as k
print(z())
print(k.a())
```

#### 모듈 작성 2

```
# auth.py
def login(_id):
    members = ['egoing', 'k8805', 'leezche']
    for member in members:
        if member == _id:
            return True
    return False
```

```
import auth
input_id = input("아이디를 입력해주세요.\n")
if auth.login(input_id):
    print('Hello, '+input_id)
else:
    print('Who are you?')
```

---

### ruby

#### 내장 모듈

```
puts(Math.sqrt(16))
```

```
4.0
```

#### 모듈 작성 1

```
# egoing.rb
module Egoing
  module_function()
  def a()
    return 'a'
  end
end
```

```
# k8805.rb
module K8805
  module_function()
  def a()
    return 'B'
  end
end
```

```
require_relative 'Egoing'
require_relative 'K8805'
puts(Egoing.a())
puts(K8805.a())
```

#### 모듈 작성 2

```
# auth.rb
module Auth
  module_function()
  def login(_id)
    members = ['egoing', 'k8805', 'leezche']
    for member in members do
        if member == _id
            return true
        end
    end
    return false
  end
end
```

```
require_relative 'Auth'
puts("아이디를 입력해주세요")
input_id = gets.chomp()
if Auth.login(input_id)
  puts('Hello, '+input_id)
else
  puts('Who are you?')
end
```