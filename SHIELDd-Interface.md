## The basics
### For windows

In windows, you need to run the program in two windows, one for the SHIELD process and one for executing commands.

Keep in mind that the windows version is slightly slower than the Linux version

So to run your SHIELDd.exe and open a new command prompt (WIN+R, "cmd", ENTER)

then drag SHIELDd.exe into the command prompt and after that, you can type in your command.

### Sending/receiving coins
Sending coins is a basic process:

`SHIELDd sendtoaddress <SHIELDaddress> <amount>`

If the transaction was succesfull you will see a string of characters in hexadecimal format.

To get your address(for receiving coins) you use this command:

`SHIELDd getaddressesbyaccount <account>` by default the account is `""`

### Importing privatekeys
To import your keys from, for example, the electrum wallet:

In the electrum wallet do `Wallet -> Private Keys -> Export` where you can get your private keys per address.
You can import it by using the `importprivkey` command which is used like so:

`SHIELDd importprivkey <key>` 

Importing can take up to 3 minutes (on windows) so it's recommended you only import the addresses you need


If you want to have more documentation you can request it on https://github.com/ShieldCoin/SHIELD/issues or https://discordapp.com/invite/kgSXKrV
