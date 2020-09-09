1. Download the newest [lemochain-distribution](https://github.com/LemoFoundationLtd/lemochain-distribution/releases), then decompress it

2. Download and install [MySQL](https://dev.mysql.com/downloads/installer/) v5.3 or any later version. Create a database named `lemochain` by the command below
```mysql
CREATE DATABASE lemochain;
```

3. Edit the `lemoserver-data/distribution-config.json` config file
- The `dbUri` line is like below (no brackets)
	```
	"dbUri": "[user]:[password]@tcp(127.0.0.1:3306)/lemochain?charset=utf8mb4"
	```
- The `coreNode` line is like `NodeID@IP:Port`
	eg:
	```
	"coreNode":"7739f34055d3c0808683dbd77a937f8e28f707d5b1e873bbe61f6f2d0347692f36ef736f342fb5ce4710f7e337f062cc2110d134b63a9575f78cb167bfae2f43@149.28.25.8:7003",
	```

4. init node id:  
	Execute `init.bat` or `init.sh`. Wait a second to its end.

5. Double click `start.bat` or Execute `start.sh` to run a boot the node. It will show the progress of blocks synchronization. Wait a moment to its end.

6. Connect to SDK:   
How to use a SDK ? Please see the [SDK document](https://github.com/LemoFoundationLtd/lemo-client). If failed startup, it maybe a cors problem. You should check the  [README](https://github.com/LemoFoundationLtd/lemochain-distribution#configuration-file) configuration file.

7. Create an account. Input the command below:
	```
	lemo.account.newKeyPair()
	```
	It will pint your account `address`, and the account `private` which is used to transfer LEMO. Please copy and save the `private` to somewhere in your computer.

8. Transfer some LEMO into the account. You can use the [Transfer Across Chain](https://develop.lemofund.com/tac) System.

9. try commands by use SDK:
	- Input `lemo.account.getBalance("YOUR ADDRESS")` to check if the LEMO is in your account
	- Input `lemo.tx.sendTx({from:"YOUR ADDRESS", to:"ANOTHER ACCOUNT ADDRESS", amount:"1000000000000000000"}, "YOUR PRIVATE")` to transfer 1 LEMO to others
	- More commands are in this [doc](https://github.com/LemoFoundationLtd/lemo-client/blob/master/README.md)