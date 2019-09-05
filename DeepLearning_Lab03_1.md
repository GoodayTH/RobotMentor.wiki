* [참고사이트](https://github.com/hunkim/DeepLearningZeroToAll/blob/master/lab-03-2-minimizing_cost_gradient_update.py)

---

> Gradient Descent 알고리즘을 직접 구현

```python
# Minimize: Gradient Descent using derivative: W -= learning_rate * derivative
learning_rate = 0.1
gradient = tf.reduce_mean((W * X - Y) * X)
descent = W - learning_rate * gradient
update = W.assign(descent)
```

> 위의 식을 언제 다적나? `tf.train.GradientDescentOptimizer(learning_rate=0.1` 충분!

![이미지](DeepLearning_Lab03_1_image_01.png)