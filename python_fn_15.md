### python

```python
i = 0
while i < 3:
    print('Hello world')
    i = i + 1
```

```python
i = 0
while i < 10:
    print('print("Hello world '+str(i*9)+'")')
    i = i + 1
```

```python
i = 0
while i < 10:
    if i == 4:
        break
    print(i)
    i = i + 1
print('after while')
```

```python
input_id = input("아이디를 입력해주세요.\n")
members = ['egoing', 'k8805', 'leezche']
for member in members:
    if member == input_id:
        print('Hello!, '+member)
        import sys
        sys.exit()
print('Who are you?')
```

---

### ruby

```
i = 0
while i < 3 do
    puts('Hello world')
    i = i + 1
end
```

```
i = 0
while i < 10 do
    puts('puts("Hello world '+(i*9).to_s()+'")')
    i = i + 1
end
```

```
i = 0
while i < 10 do
    if i == 4
        break
    end
    puts(i)
    i = i + 1
end
print('after while')
```

```
puts("아이디를 입력해주세요")
input_id = gets.chomp()
members = ['egoing', 'k8805', 'leezche']
for member in members do
    if member == input_id
        puts('Hello!, '+member)
        exit
    end
end
puts('Who are you?')
```