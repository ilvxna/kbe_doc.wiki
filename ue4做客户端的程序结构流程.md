请问高手们，ue4做客户端和kbengine服务器通信时，整个客户端的架构我看了代码，包括了kbengine插件层、kbe_scripts层和ue_scrpits代码，不太明白他们是如何调用的，像玩家动作和玩家攻击如何发送到服务器并同步到其它客户端，我想在demo中增加**开枪射击**功能应该怎么做？

你看看死亡后是怎么复活的。
通过UI触发事件， 最终调用客户端avatar的本地方法，通过cellCall调用服务器def中的cell方法。

```C++
void Avatar::__init__()
{
        // 注册事件
        if (isPlayer())
        {
                KBENGINE_REGISTER_EVENT_OVERRIDE_FUNC("relive", "relive", [this](const UKBEventData* pEventData)
                {
                        const UKBEventData_reqRelive& data = static_cast<const UKBEventData_reqRelive&>(*pEventData);
                        reqRelive(data.reliveType);
                });
        }
}


void Avatar::reqRelive(uint8 reliveType)
{
        DEBUG_MSG("Avatar::reqRelive(): reqRelive");
        cellCall("relive", reliveType);
}
```
**问**：这个明白了，但是还有个问题不太明白，就是玩家在移动和跳跃时，是如何通知服务器并同步到其它客户端的？

**答**：那是引擎默认功能，不需要太关心，总之帮你完成了。玩家的位置由kbmian设置到插件自动上报了