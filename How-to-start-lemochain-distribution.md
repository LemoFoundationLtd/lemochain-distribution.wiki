1. Download the newest [lemochain-distribution](https://github.com/LemoFoundationLtd/lemochain-distribution/releases), then decompress it

2. Download and install [MySQL](https://dev.mysql.com/downloads/installer/) v5.3 or any later version. Create a database named `lemochain` by the command below
```mysql
CREATE DATABASE lemochain;
```

3. Set the database user and password:  
Edit the `dbUri` line in file `distribution-config.json` like below (no brackets)
```
"dbUri": "[user]:[password]@tcp(127.0.0.1:3306)/lemochain?charset=utf8mb4"
```
4. Configured to connect to a remote node:   
   Edit the `coreNode` line in file `distribution-config.json` like below`NodeID@IP:Port`.   
eg:
```
"coreNode":"7739f34055d3c0808683dbd77a937f8e28f707d5b1e873bbe61f6f2d0347692f36ef736f342fb5ce4710f7e337f062cc2110d134b63a9575f78cb167bfae2f43@149.28.25.8:7003",
```

5. Double click `start.bat` or `start.sh` to run a LemoChain node. It will show the progress of blocks synchronization. Wait a moment to its end.

6. Connect to SDK:   
How to start a SDK ? Please click on the [SDK](https://github.com/LemoFoundationLtd/lemo-client). If failed startup, Please click on the [README](https://github.com/LemoFoundationLtd/lemochain-distribution/blob/master/README.md) to check configuration file.


7. Create an account. Input the command below:
	```
	lemo.account.newKeyPair()
	```
	It will pint your account `address`, and the account `private` which is used to transfer LEMO. Please copy and save the `private` to somewhere in your computer.

8. Apply for LEMO on dev-net:  
Subscribe the official account in wechat named `LemoChain` . Send your account address, then you can receive LEMO on dev-net  
![wechat qr code](https://raw.githubusercontent.com/wiki/LemoFoundationLtd/lemochain-go/wechat_LemoChain.jpg)

9. try commands by use SDK:
	- Input `lemo.account.getBalance("YOUR ADDRESS")` to check if the LEMO is in your account
	- Input `lemo.tx.sendTx("YOUR PRIVATE", {to:"ANOTHER ACCOUNT ADDRESS", amount:"10000000000000000"})` to transfer LEMO to others
	- More commands are in this [doc](https://github.com/LemoFoundationLtd/lemo-client/blob/master/README.md)

