**问**：
1、kbe的方向值是弧度还是角度呀？我看客户端代码，在弧度和角度之间转换。
2、如果定义的时候，不把position定义成Volatile，是不是onUpdateData_XXX 这套消息就不起作用了？

**答**：
服务器是弧度， 客户端U3D是角度。

position如果在Volatile定义中取消更新， 那么就不会广播消息出去了？

**问**：
direction无论是否在Volatile中定义，总是会广播出去的，对吧
另外，能在Volatile定义的，现在只有position和direction值，脚本中定义的其他位置变量不可以对吧？

**答**：
direction可以更细致的定义， 其中yaw pitch等就是direction的xyz