我想调用interface，平台调我服务端的接口，通过id找到avatar，给avatar添加金币，但是不知道该怎么入手，Poller的代码应该在哪里开始，是在base里面的kbemain中吗？有没有类型的demo看一下啊？

看scripts/interface目录中的kbmain.py的注释。
scripts/interface/poller.py监听本地端口， 平台回调到poller.py，得到信息后你再调用        KBEngine.chargeResponse， 将数据放到datas参数中。
baseapp会收到回调。
通过KBEngine.chargeResponse能够将信息推送到baseapp层entity.charge时给入的回调，或者onLoseChargeCB接口。