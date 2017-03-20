因为 dumplings 基于egg开发，启动过程中会拉起master，agent，worker这三类进程。
具体内容可以参考[egg文档-多进程模型和进程间通讯](https://eggjs.org/zh-cn/core/cluster-and-ipc.html)

* dumplings 在设置了worker数量为1. 

通过指定的端口号找出监听该端口的master进程号，进而终结掉该进程

```Shell
#===============================================
# Copyright (C) 2017 All rights reserved.
#=============================================== 
# Filename:   killTargetProcess.sh
# Author:     miaoyou.gmy
# Date:       2017-03-07
# Description: 
# 
# Modification: 
# 
#===============================================
#!/bin/bash


PORT=$1


kill -9 $(lsof -i:$PORT -t) 2> /dev/null

```