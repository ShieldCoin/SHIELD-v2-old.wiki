# Mining XSH

## Chose your program
### GPU (nvidia)
This method should support all algo's we use.
Use one of the programs listed on: http://ccminer.org/
You can use a custom version of ccminer aswell, but you'll have to find that by yourself.

### GPU (amd)
Using the default sgminer you might not be able to mine on all algo's.
Available algo's are: "scrypt", "lyra2re", "groestl"(untested)
Downloadable from: https://github.com/nicehash/sgminer/releases

### CPU
Using the following link you can use scrypt to mine, no other algo's are supported with this version.
https://github.com/LucasJones/cpuminer-multi/releases

## Setting up your .bat file
First make a .bat file in the same directory as the .exe file from your selected mining software.
Now you can edit it to tweak or make your mining configuration.

these bat files usually look something like this:

```
<MiningSoftware> -<a|k> <Algo> -o stratum+tcp://<pool_address>:<Algo_Port> -u XSHWALLETADDRESS -p c=XSH
```

for example:

```
ccminer -a lyra2v2 -o stratum+tcp://pool.bilbotel.fr:5766 -u STKcaQS8MVBs1C457k89pCvverLvH58a1w -p c=XSH
```

## Getting the configuration right
Sometimes it's hard to get the configuration of your mining correct.
A lot of the info required to run the software are already available, so all you need to do is look it up.
Here are some instructions on getting that info.

### Algo
The algorithm you take, is just a choice(although cpu only has one with the current software). With our coin you can choose from the algorithm: `Scrypt, x17, groestl, blake2s, lyra2v2`

### Pool Address
For the pool_address you can look it up at one of our pools:

```
xsh.uMine.org
Beardedpool.fr(on hold)
uMine.org
Bigmine.org
Bilbotel.fr
Mining-Dutch
AntMinepool
Pool.n-engine
TheBSODPool
```

It's almost always located on the main page, where they give an example miner configuration.

### Algo Port
The Algo port is also located on the pool's site:
It takes a different port per algo per site, the port is usually situated next to the Algo name in the table of Algo's, Coins and miners.

Example:
bilbotel.fr has x17 on the table on the left which has port 3573

# Full examples

## AMD

Download and extract the windows version of: https://github.com/nicehash/sgminer/releases

First make a .bat file in the same directory as the .exe file from your selected mining software. Now you can edit it to tweak or make your mining configuration.

put in it something like:
```
sgminer -k lyra2v2 -o stratum+tcp://xsh.umine:4533 -u STKcaQS8MVBs1C457k89pCvverLvH58a1w -p c=XSH
```