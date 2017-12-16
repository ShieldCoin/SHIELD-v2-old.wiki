## a) Dumping your private key

### For SHIELD-qt (QT wallets) or SHIELDd (CMD wallets):

_**Note:** If you want to make a paper wallet, send all the coins you want on the paper wallet to a single address. This address will be the one used for the paper wallet._

_**Note:** CMD wallet users: skip to step 2, and type `./SHIELDd` (Linux) or `SHIELDd` (Windows) before all commands._

   _e.g. `./SHIELDd listaddressgroupings`_

1. Go to `Help > Debug window` then choose the `Console` tab.

2. If you have encrypted your wallet, enter this command to temporarily unlock it (skip this step if unencrypted):

       walletpassphrase "<password>" 100000000

   e.g. `walletpassphrase "don't use this password" 100000000`

   _**Note:** If you get an error about staking/mining/minting, please restart the wallet and try again._<br>

3. Using the address you want the private key for (e.g. the address you sent all your coins to, in the case of a paper wallet), enter this command:

       dumpprivkey <address>
   e.g. `dumpprivkey SWzQc7UHbBC2Rd1UP4GbDEHS7ruZQPBKSH`

   The console should show a long string of text beginning with "V". This is the **private key** associated with that address. Repeat this step for any other address you want the private key for.

   _**Note:** If you're not sure how many coins each address holds, enter the following command:_

       listaddressgroupings

### For Electrum wallets:

_**Note:** If you want to make a paper wallet (and don't want to continue using Electrum), send all the coins you want on the paper wallet to a single address. This address will be the one used for the paper wallet._

1. On the toolbar at the top, choose `Wallet > Private keys > Export`. Type in your password (if you have one) and wait until the window contents load.

2. Find the address you want the private key for on the left-hand column (e.g. the address you sent all your coins to, in the case of a paper wallet) and copy its corresponding **private key** from the right-hand column (these are long strings of text beginning with "V"). Repeat this step for any other address you want the private key for.

   _**Note:** If you're not sure how many coins each address holds, go to the main Electrum window and choose the `Addresses` tab._

## b) Making a paper wallet out of a private key

_**Note:** After you make a paper wallet with the private key from above, **you can't continue using the Electrum wallet**; any coins sent from that Electrum wallet address will empty your paper wallet. But if you were using the QT or CMD wallets and moved your coins to a single address, you can use it and the paper wallet simultaneously._

1. Go to: https://paper.shieldcurrency.com/ to begin. 

   Or, if you prefer to work with an offline version for more security, extract the contents of `https://github.com/erfan007p/XSH-Wallet-Generator/archive/master.zip`, disconnect your internet and run `index.html` in a browser instead.

2. Press `Skip >>` on the right-hand side (you already have a private key).

3. Choose the `Paper Wallet` tab along the top, and insert your **private key** into the `Enter your own WIF private key` field.

4. Choose a design from the dropdown menu, then press `Apply >>`.

5. Press `Print`, choose the appropriate layout options (e.g. landscape) and print out your wallet directly to a printer. Please refrain from printing to a PDF for security reasons.

6. Go to the `Single Wallet` tab and follow the steps as to how to fold your new paper wallet.







