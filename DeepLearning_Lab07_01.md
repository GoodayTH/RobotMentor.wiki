* [Youtube](https://www.youtube.com/watch?v=oSJfejG2C3w&list=PLlMkM4tgfjnLSOjrEJN31gZATbcj_MpUm&index=21&t=0s)
* [Code](https://github.com/hunkim/DeepLearningZeroToAll/blob/master/lab-07-1-learning_rate_and_evaluation.py)

---

![이미지](DeepLearning_Lab07_01_Image_01.png)

* Overshooting 문제
* Small learning rate 문제

* [Lab07](DeepLearning_Lab07)와 코드는 동일 아래부분만 수정한다.

---

### Overshooting

```python
# Try to change learning_rate to small numbers
optimizer = tf.train.GradientDescentOptimizer(learning_rate=10.0).minimize(cost)
```

---

### Small learning rate

```python
# Try to change learning_rate to small numbers
optimizer = tf.train.GradientDescentOptimizer(learning_rate=1e-10).minimize(cost)
```