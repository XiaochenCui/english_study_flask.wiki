# 奇怪的错误

在model.py第160行User.words_extent_increase()方法中

```python
self.words_today[i] = value
```

并不会改变self.words_today的值（只会暂时改变，新值无法被commit）

代码被迫改为：

```python
self.words_today = self.words_today[:i]+[value]+self.words_today[i:]
```

请思考这是为什么



