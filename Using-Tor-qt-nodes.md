# QT Tor
Add this to your SHIELD.conf in %appdata%/SHIELD/ or ~/.SHIELD/

```
onlynet=tor
connect=2bbcmwbxoicst2h2.onion
connect=egwk5cpy557dphqm.onion
connect=catogooot5rsf3li.onion
```

Remove any addnode to non tor addresses

Run a tor client, Tor browser of daemon is fine.

Make a shortcut to your SHIELD-qt.exe

Right click the newly created shortcut, go to properties > Target and add `"-tor=127.0.0.1:9150"` (tor can also use 9050, you can check in torrc, the launcher or Tor browser at the proxy settings)

Now your IP will be hidden at all times using the tor network