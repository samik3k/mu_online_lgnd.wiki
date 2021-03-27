# Settings
You need to add rows in DB **game** table **settings**
(0, "GameServer.Active", 1) turn on gameserver
(0, "Account.ConnectCheckTime", 180) time to login
(0, "Network.MaxConnectionPerIP", 10) max connections from ip

# Client side
Do not use 127.0.0.1 ip in main, main will close every time.

Use any local ip on your system.

Update serverlist.bmd in client, add line with serverId = 0.

Coz first server in serverlist form server have id = 0.