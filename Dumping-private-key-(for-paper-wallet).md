## Dumping your private key

### SHIELD-qt or SHIELDd

Assuming you want to make a paper wallet, send all your coins to one of your addresses(if you have multiple). This address will be the one used for the paper wallet.

Go to `help(toolbar) > debug console(tab in the new window)`

Use the following format of commands(you only need to do it if you have `encrypted` your wallet):

`walletpassphrase <password> 10000000` e.g. `walletpassphrase "don't use this password" 100000000`

If you got a error about staking/mining/minting try restarting the wallet.<br>
Make sure to use the address you send all your coins to for the next step.<br>
Then use this format of commands:

`dumpprivkey <address>` e.g. `dumpprivkey SWzQc7UHbBC2Rd1UP4GbDEHS7ruZQPBKSH`

Now it should show a long string of text beginning with "V" this is your private key.

### Electrum wallet

Assuming you want to make a paper wallet (not using the electrum wallet after this) send all your coins to one of your addresses. This address will be the one used for the paper wallet.

Goto `wallet(toolbar) > private keys > export` type in your password and wait until all private keys are loaded in.

Pick the address where you send all your coins to, and copy it's private key.

## Making a paper wallet out of a private key

Make sure to have your private key from the steps above if you want to `convert` your wallet (with qt you could get away without converting if you have one address which you use, you would just have 2 wallets with the same content).

To make your paper wallet

first go to: https://paper.shieldcurrency.com/

Press skip, because you already have a private key

Now go to the paper wallet tab, and insert your private key into the `Enter your own WIF private key` field.

Choose a design, and press apply

Press print, and print out your wallet.

You can follow the instructions in the `Single wallet` tab for how to fold your new paper wallet.







