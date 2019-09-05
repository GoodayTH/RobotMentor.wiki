* [YouTube](https://www.youtube.com/watch?v=ZYX0FaqUeN4&list=PLlMkM4tgfjnLSOjrEJN31gZATbcj_MpUm&index=25&t=0s)
* [Code](https://github.com/hunkim/DeepLearningZeroToAll/blob/master/lab-08-tensor_manipulation.ipynb)

---

> 위에 코드 사이트로 가서 보는게 가장 정확(설명 잘 되어 있음.)
>
> tensor에 대한 기본적 내용을 정리

---

### import python

```python
# https://www.tensorflow.org/api_guides/python/array_ops
import tensorflow as tf
import numpy as np
import pprint
tf.set_random_seed(777)  # for reproducibility

pp = pprint.PrettyPrinter(indent=4)
sess = tf.InteractiveSession()
```

---

### Simple Array

```python
t = np.array([0., 1., 2., 3., 4., 5., 6.])
pp.pprint(t)
# array([ 0.,  1.,  2.,  3.,  4.,  5.,  6.])

print(t.ndim) 
# rank
# 1

print(t.shape) 
# shape
# (7,)

print(t[0], t[1], t[-1])
# array의 요소 출력
# 0.0 1.0 6.0

print(t[2:5], t[4:-1])
# [ 2.  3.  4.] [ 4.  5.]

print(t[:2], t[3:])
# [ 0.  1.] [ 3.  4.  5.  6.]
```

---

### 2차원 배열(2D Array)

```python
t = np.array([[1., 2., 3.], [4., 5., 6.], [7., 8., 9.], [10., 11., 12.]])
pp.pprint(t)
# array([[  1.,   2.,   3.],
#       [  4.,   5.,   6.],
#       [  7.,   8.,   9.],
#       [ 10.,  11.,  12.]])

print(t.ndim) 
# rank
# 2

print(t.shape) 
# shape
# (4, 3)
```

---

### Shape, Rank, Axis

```python
t = tf.constant([1,2,3,4])
tf.shape(t).eval()
# array([4], dtype=int32)
# Shape : [4]
# Rank : [1]

t = tf.constant([[1,2],
                 [3,4]])
tf.shape(t).eval()
# array([2, 2], dtype=int32)
# Shape : [2, 2]
# Rank : [2]

t = tf.constant([[[[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]],[[13, 14, 15, 16], [17, 18, 19, 20], [21, 22, 23, 24]]]])
tf.shape(t).eval()
# array([1, 2, 3, 4], dtype=int32)
# Shape : [1, 2, 3, 4]
# Rank : [4]
```

---

### Matmul, multiply

```python
matrix1 = tf.constant([[1., 2.],[3., 4.]])
matrix2 = tf.constant([[1.],[2.]])
print("Metrix 1 shape", matrix1.shape)
# [2, 2]
print("Metrix 2 shape", matrix2.shape)
# [2, 1]
tf.matmul(matrix1, matrix2).eval()
# array([[5.],[11.]], dtype=float32)
```

```python
(matrix1*matrix2).eval()
# array([[1., 2.],[6., 8.]], dtpye=float32)
```

### Metrix Broadcasting

> Braodcasting : Shape이 다르더라도 Metrix연산을 가능하게 해준다.
>
> 주의해야한다.!

```python
matrix1 = tf.constant([[3., 3.]])
matrix2 = tf.constant([[2., 2.]])
(matrix1 + matrix2).eval()
# array([[5., 5.]], dtype=float32)
# 여긴 정상적이니 Okay
```

```python
matrix1 = tf.constant([[1., 2.]])
matrix2 = tf.constant(3.)
(matrix1 + matrix2).eval()
# array([[4., 5.]], dtype=float32)
```

```python
matrix1 = tf.constant([[1., 2.]])
matrix2 = tf.constant([3., 4.])
(matrix1 + matrix2).eval()
# array([[4., 6.]], dtype=float32)
```

```python
matrix1 = tf.constant([[1., 2.]])
matrix2 = tf.constant([3.],[ 4.]])
(matrix1 + matrix2).eval()
# array([[4., 5.],[5., 6.]], dtype=float32)
```

---

### Reduce mean

> 

```python
tf.reduce_mean([1, 2], axis=0).eval()
# 1
# 평균은 1.5 인데 왜 1이나오지??
# 값이 integer라서
```

```python
x = [[1., 2.],
     [3., 4.]]

tf.reduce_mean(x).eval()
# 2.5

tf.reduce_mean(x, axis=0).eval()
# axis=0 y축의 평균을 구해라
# array([ 2.,  3.], dtype=float32)

tf.reduce_mean(x, axis=1).eval()
# axis=1 x축의 평균을 구해라
# array([ 1.5,  3.5], dtype=float32)

tf.reduce_mean(x, axis=-1).eval()
# 
# array([ 1.5,  3.5], dtype=float32)
```

### Reduce Sum

```python
tf.reduce_sum(x).eval()
# 10.0

tf.reduce_sum(x, axis=0).eval()
# axis=0 y축의 합을 구해라
# array([ 4.,  6.], dtype=float32)

tf.reduce_sum(x, axis=-1).eval()
# axis=1 x축의 합을 구해라
# array([ 3.,  7.], dtype=float32)

tf.reduce_mean(tf.reduce_sum(x, axis=-1)).eval()
# 5.0
```

---

### Argmax

```python
x = [[0, 1, 2],
     [2, 1, 0]]
tf.argmax(x, axis=0).eval()
# axis=0 y축의 가장 큰 index를 출력
# array([1, 0, 0])

tf.argmax(x, axis=1).eval()
# axis=1 x축의 가장 큰 index를 출력
# array([2, 0])

tf.argmax(x, axis=1).eval()
# array([2, 0])
```

---

### Reshape (중요)

```python
t = np.array([[[0, 1, 2], 
               [3, 4, 5]],
              
              [[6, 7, 8], 
               [9, 10, 11]]])
t.shape
# (2, 2, 3)

tf.reshape(t, shape=[-1, 3]).eval()
# array([[ 0,  1,  2],
#       [ 3,  4,  5],
#       [ 6,  7,  8],
#       [ 9, 10, 11]])

tf.reshape(t, shape=[-1, 1, 3]).eval()
# array([[[ 0,  1,  2]],
#
#       [[ 3,  4,  5]],
#
#       [[ 6,  7,  8]],
#
#       [[ 9, 10, 11]]])
```

#### squeeze

```python
tf.squeeze([[0], [1], [2]]).eval()

# array([0, 1, 2], dtype=int32)
# 하나의 배열로 만들어준다.
```

#### expand

```python
tf.expand_dims([0, 1, 2], 1).eval()

# array([[0],
#        [1],
#        [2]], dtype=int32)
# 디멘젼의 변화를 주고싶다
```

---

### one hot

> 들어온 input의 값을 보고 몇 번째 index가 hot인지 리턴(아래 참고)

```python
tf.one_hot([[0], [1], [2], [0]], depth=3).eval()

# array([[[ 1.,  0.,  0.]],
#
#        [[ 0.,  1.,  0.]],
#
#        [[ 0.,  0.,  1.]],
#
#        [[ 1.,  0.,  0.]]], dtype=float32)
```

> one_hot을 하면 shape을 조정해주는 것이 좋음.

```python
t = tf.one_hot([[0], [1], [2], [0]], depth=3)
tf.reshape(t, shape=[-1, 3]).eval()

# array([[ 1.,  0.,  0.],
#        [ 0.,  1.,  0.],
#        [ 0.,  0.,  1.],
#        [ 1.,  0.,  0.]], dtype=float32)
```

---

### Casting

```python
tf.cast([1.8, 2.2, 3.3, 4.9], tf.int32).eval()

# array([1, 2, 3, 4], dtype=int32)
```

```python

tf.cast([True, False, 1 == 1, 0 == 1], tf.int32).eval()

# array([1, 0, 1, 0], dtype=int32)
```

---

### Stack

```python

x = [1, 4]
y = [2, 5]
z = [3, 6]

# Pack along first dim.
tf.stack([x, y, z]).eval()

# array([[1, 4],
#        [2, 5],
#        [3, 6]], dtype=int32)
```

```python
tf.stack([x, y, z], axis=1).eval()

# array([[1, 2, 3],
#        [4, 5, 6]], dtype=int32)
```

---

### ones and zeros like

> 배열과 같은 사이즈로 0, 1로 새로운 배열을 만들어준다.

```python
x = [[0, 1, 2],
     [2, 1, 0]]

tf.ones_like(x).eval()

# array([[1, 1, 1],
#        [1, 1, 1]], dtype=int32)
```

```python
tf.zeros_like(x).eval()


# array([[0, 0, 0],
#        [0, 0, 0]], dtype=int32)
```

---

### zip

> 배열을 한 방에 처리

```python
for x, y in zip([1, 2, 3], [4, 5, 6]):
    print(x, y)
```

```python
for x, y, z in zip([1, 2, 3], [4, 5, 6], [7, 8, 9]):
    print(x, y, z)
```