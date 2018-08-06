ID的设置http://kbengine.org/cn/docs/installation.html说得比较清楚了。

至于修改start_server.sh就更简单了：
例如：机器A
```python
start_server.sh：
   
#!/bin/sh

export KBE_ROOT=$(cd ../; pwd)
export KBE_RES_PATH="$KBE_ROOT/kbe/res/:$KBE_ROOT/kbengine_demos_assets:$KBE_ROOT/kbengine_demos_assets/res/:$KBE_ROOT/kbengine_demos_assets/scripts/"
export KBE_BIN_PATH="$KBE_ROOT/kbe/bin/server/"

echo KBE_ROOT = "${KBE_ROOT}"
echo KBE_RES_PATH = "${KBE_RES_PATH}"
echo KBE_BIN_PATH = "${KBE_BIN_PATH}"

sh ./kill_server.sh

$KBE_BIN_PATH/machine --cid=2129652375332859700 --gus=1&
$KBE_BIN_PATH/logger --cid=1129653375331859700 --gus=2&
$KBE_BIN_PATH/interfaces --cid=1129652375332859700 --gus=3&
$KBE_BIN_PATH/dbmgr --cid=3129652375332859700 --gus=4&
$KBE_BIN_PATH/baseappmgr --cid=4129652375332859700 --gus=5&
$KBE_BIN_PATH/cellappmgr --cid=5129652375332859700 --gus=6&
```



机器B：
```python
start_server.sh
#!/bin/sh

export KBE_ROOT=$(cd ../; pwd)
export KBE_RES_PATH="$KBE_ROOT/kbe/res/:$KBE_ROOT/kbengine_demos_assets:$KBE_ROOT/kbengine_demos_assets/res/:$KBE_ROOT/kbengine_demos_assets/scripts/"
export KBE_BIN_PATH="$KBE_ROOT/kbe/bin/server/"

echo KBE_ROOT = "${KBE_ROOT}"
echo KBE_RES_PATH = "${KBE_RES_PATH}"
echo KBE_BIN_PATH = "${KBE_BIN_PATH}"

sh ./kill_server.sh

$KBE_BIN_PATH/machine --cid=2129652375332859700 --gus=1&
$KBE_BIN_PATH/baseapp --cid=6129652375332859700 --gus=7&
$KBE_BIN_PATH/cellapp --cid=7129652375332859700 --gus=8&
$KBE_BIN_PATH/loginapp --cid=8129652375332859700 --gus=9&
```


先在机器A上执行start_server.sh，后在机器B上执行start_server.sh，注意每台机器上都需要有一个进程machine