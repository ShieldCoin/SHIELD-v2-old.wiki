# Using Tor nodes with the QT wallet
1. Add the following to your `SHIELD.conf` in `%appdata%/SHIELD/` (Windows) or `~/.SHIELD/` (Linux):

   ```
   onlynet=tor
   connect=2bbcmwbxoicst2h2.onion
   connect=egwk5cpy557dphqm.onion
   connect=catogooot5rsf3li.onion
   ```
2. Remove any `addnode=` lines to non-Tor (non-"onion") addresses.

3. Run a Tor client such as the Tor daemon (e.g. `tor.exe` from the "expert bundle" at https://www.torproject.org/download/download).

4. Right-click and `Copy` your `SHIELD-qt.exe`, then `Paste Shortcut` to create a shortcut.

5. Right-click the newly-created shortcut, go to `Properties`, then add `"-tor=127.0.0.1:9050"` at the end of the `Target` field.

   e.g. `D:\SHIELD-qt.exe -tor=127.0.0.1:9050`

   _**Note:** Tor may use port 9150 instead (e.g. for the browser bundle). If the above doesn't work, change the port to 9150 and try again._

Now your wallet's node IP will be hidden at all times through the Tor network.