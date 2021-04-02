# Client side
Do not use 127.0.0.1 ip in main, main will close every time.\
Use any local ip on your system.\
Update serverlist.bmd in client, add line with serverId = 0.\
Coz first server in serverlist form server have id = 0.

# EndDec encryption
If you downloaded (or git clone) server sources from [@mesosa's git](https://github.com/DimensionGamers/Lgd-Server) you need to add enc/dec from client to server.\
Look in client source for:
* `static const BYTE key_1`
* `static const BYTE key_2`
* `static const BYTE key_final`

Find same (example `static const uint8 key_1`) in server source, replace.\
You need to replace `all 3 variables`. **EncDec.h** file in both sources.

# Settings
Full list of [server settings](https://github.com/samik3k/mu_online_lgnd/wiki/Server-settings)  
You need to add (if you using empty table otherwise update) rows in DB:
```sql
INSERT INTO mu_online_game.settings VALUES
(0, 'GameServer.Active', 1), # turn on gameserver
(0, 'Account.ConnectCheckTime', 180), # time to login
(0, 'Network.MaxConnectionPerIP', 10); # max connections from ip
```

# Serial and version
Current game version and serial in DB:\
`static const char ClientVersion[8] = "1.07.17";`\
`static const char ClientSerial[17] = "jw45af7xf4wxj198";`\
Dont change for now, it's pointless coz server unplayble.

Gameserver part stored in `mu_online_game.settings`:
```sql
INSERT INTO mu_online_game.settings VALUES
(0, 'GameServer.Serial', 'jw45af7xf4wxj198'),
(0, 'GameServer.Version', '1.07.17');
```
_Without this part gs will crash_