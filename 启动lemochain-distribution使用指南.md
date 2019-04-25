
1. 下载最新[lemochain-distribution](https://github.com/LemoFoundationLtd/lemochain-distribution/releases)，解压缩
2. 下载安装[MySQL](https://dev.mysql.com/downloads/installer/) v5.3 或以上版本，也可以使用云数据库。然后创建一个名为`lemochain`的库，命令如下
```mysql
CREATE DATABASE lemochain;
```

3. 配置数据库账号密码：  
解压缩后得到`distribution-config.json`配置文件，修改其中的`dbUri`部分，格式如下(不含中括号)
```
"dbUri": "[用户名]:[密码]@tcp(127.0.0.1:3306)/lemochain?charset=utf8mb4",
```   
如果是使用的远程数据库（云数据库）则把数据库IP`127.0.0.1`修改为对应的远程IP即可。

4. 配置连接远程`lemochain-core`节点:   
   在配置文件`distribution-config.json`中，修改其中的`coreNode`部分，格式为`NodeID@IP:Port`.以下是配置连接一个测试网的节点：
```
"coreNode":"7739f34055d3c0808683dbd77a937f8e28f707d5b1e873bbe61f6f2d0347692f36ef736f342fb5ce4710f7e337f062cc2110d134b63a9575f78cb167bfae2f43@149.28.25.8:7003",
```

5. 启动LemoChain-distribution端：  
双击运行`start.bat`或者是`start.sh`，这时会自动同步到最新区块。开始会疯狂的同步，同步时间由机器性能和当前高度决定，直到区块变成一个一个的同步过来之后则表示已经和lemochain-core端完成了同步操作。

6. lemochain-distribution连接到SDK：   
    如何启动一个SDK来与distribution端交互请转到[SDK](https://github.com/LemoFoundationLtd/lemo-client)。如果启动SDK不成功可能的原因是跨域的问题，请转到[README](https://github.com/LemoFoundationLtd/lemochain-distribution/blob/master/README.md) 确认配置文件`distribution-config.json`是否配对。

7. 创建账号。在节点客户端里输入以下命令：
	```
	lemo.account.newKeyPair()
	```
	这里打印出的`address`就是你的账号地址。`private`是你的私钥，转账时会用到它，需要自己找个地方记录保存下来

8. 申请测试LEMO：  
关注微信公众号`LemoChain`，发送你的账号地址（注意不要带引号），即可收到测试LEMO  
![公众号二维码](https://raw.githubusercontent.com/wiki/LemoFoundationLtd/lemochain-go/wechat_LemoChain.jpg)

9. 体验SDK的各种功能：
	- 输入`lemo.account.getBalance("你的账号地址")` 查询测试LEMO是否到账
	- 输入`lemo.tx.sendTx("你的私钥", {to:"另一个账户地址", amount:"10000000000000000"})` 发送LEMO给其它账户
	- 更多命令可以查看这篇[文档](https://github.com/LemoFoundationLtd/lemo-client/blob/master/README_zh.md)
