**问**：
```python 
executeRawDatabaseCommand
```

生成的结果前面都会加上b‘’，请问这个怎么去掉？

**答**：
生成的结果是bytes， 要去掉你要自己编码b'aaa'.decode("utf8")， 查查资料吧， 纯python的东西。
```pyton
int(b'1')
```
python的东西，bytes 类型的字符串就会显示为  b'aaa'，如果你想得到  'aaa'，只需要将
```python
b'aaa'.decode()
```
或者:
```python
b'aaa'.decode("utf8")
```