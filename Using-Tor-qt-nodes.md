# Using Tor nodes with the QT wallet
1. Add the following to your `SHIELD.conf` in `%appdata%/SHIELD/` (Windows)l, `~/.SHIELD/` (Linux) or `~/Library/Application Support/SHIELD` for mac:

   ```
   onlynet=tor
   connect=2bbcmwbxoicst2h2.onion
   connect=egwk5cpy557dphqm.onion
   connect=catogooot5rsf3li.onion
   connect=ehkl7b74bygj7asc.onion
   connect=sclmhhu5oz3uqhwn.onion
   connect=ltp6mab2k2zms2so.onion
   connect=ouktd5f4ddhqih3e.onion
   connect=fb5afzj74jobwn5b.onion
   connect=kbb2bzqok3sefno2.onion
   connect=k3an3vwyanfqn6md.onion
   connect=y4gj4xiispj2sic3.onion
   connect=vrf6vnlefe2zpgmq.onion
   connect=vd2jhz4clcreg7xv.onion
   connect=w3z6kpzdtxbphrwy.onion
   connect=cx4ym6mbf6rw7nbd.onion
   connect=oj4k7gr3e6a4zgvc.onion
   connect=w4zigl6cpm3viocu.onion
   connect=pv6wdgmopellnhwq.onion
   connect=7woi5h3mn5t73rc3.onion
   connect=466ll6hop2ihx43f.onion
   connect=m5wkhjmsu6tno7vg.onion
   connect=vlbkobjzqdz4jtav.onion
   connect=va7aht25p4davcp7.onion
   tor=127.0.0.1:9050
   ```
   _**Note:** Tor may use port 9150 instead (e.g. for the browser bundle). If the above doesn't work, change the port to 9150 and try again._

2. Remove any `addnode=` lines to non-Tor (non-"onion") addresses.

3. Run a Tor client such as the Tor daemon (e.g. `tor.exe` from the "expert bundle" at https://www.torproject.org/download/download).

Now your wallet's node IP will be hidden at all times through the Tor network.