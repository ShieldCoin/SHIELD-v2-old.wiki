# Basic instructions



In the electrum wallet do Wallet -> Private Keys -> Export where you can get your private keys per address.
We recommend only importing keys with balance as importing keys can take a long time.


In your top-bar menu select Help > DebugWindow<br>
IF you have 'encrypted' your wallet you will first need to unlock it with `walletpassphrase <password> 100000`<br>
And then type ` importprivkey <key>`

Your command will look something `importprivkey ab219ce819fdab219ce819fdab219ce819fd`

Then hit enter and you have to wait for ~2min after it's done it will make a new line without command.
Now you have imported your keys


If you are having trouble with locked wallets goto: https://bitcointalk.org/index.php?topic=2234453.msg24004974#msg24004974

If you are getting code -4 see: https://bitcointalk.org/index.php?topic=2234453.msg24005161#msg24005161