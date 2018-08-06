**问**：

def文件中定义了这么一个函数(CellMethods)  
```xml
<requestHandsUp>
   <Exposed>
   </Exposed>
   <Arg>ENTITY_ID</Arg>  
   <Arg>BOOL</Arg>  
  </requestHandsUp>
```
python脚本这么实现：
```python
def requestHandsUp(self, desEntityId, isValue):
  _pitboss = KBEngine.entities.get(desEntityId)
  if (isinstance(_pitboss, PitBoss)):
   _pitboss.requestHandsUp(self.id, isValue)
  else:
   pass
  pass
```
客户端这么调用：
```c#
  public void requestHandsUp(Int32 pitbossId, bool isValue)
  {
   cellCall ("requestHandsUp", new object[]{pitbossId, isValue});
  }
```
结果出现了这么个错误，为什么啊？
``` log
S_ERR    cellapp01 24906 8001  [2015-04-13 15:37:39 618] - TypeError: requestHandsUp() takes 3 positional arguments but 4 were given
```