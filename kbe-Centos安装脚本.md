```bash
#!/bin/bash

#基本安装开始
echo "一键安装kbengine依赖包"
echo "安装g++中..."
yum install -y gcc-c++ libstdc++-devel
echo "安装g++完成."


yum install -y unzip zip

yum install -y lrzsz

yum -y install telnet

echo "安装mysql中..."
yum install -y openssl-devel 
yum install -y mysql
wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm
rpm -ivh mysql-community-release-el7-5.noarch.rpm
yum install -y mysql-server
yum install -y mysql-devel
echo "安装mysql完成"


echo "删除的安装包"
rm -rf mysql-community-release-el7-5.noarch*
#基本安装结束

#kbe文件准备开始
echo "下载kbe[注意版本]"
wget https://github.com/kbengine/kbengine/archive/v0.9.18.zip

echo "解压kbe"
unzip *.zip
echo "解压kbe完毕"

echo "kbe目录改名"
mv kbengine-*  kbengine

echo "删除的安装包"
rm -rf *.zip

echo "下载kbe插件"
wget https://github.com/kbengine/kbengine_demos_assets/archive/v0.9.18.zip
unzip *.zip

echo "删除kbe本身的插件,为新的插件做准备"
rm -rf kbengine/assets

echo "删除的安装包"
rm -rf *.zip

echo "将新的插件放进kbe里面"
mv kbengine_demos_assets* kbengine/assets
#kbe文件准备结束


#kbe文件编译开始
echo "=====================================================编译bke========================================================================="
cd kbengine/kbe/src
chmod -R 755 .
make
cd root
#kbe文件编译结束
```