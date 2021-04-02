# Step 1: add in db
So you need to add to 2 tables data:
1. You need to add (your_new_server_id, world), for each world that would be on this server:\
`insert into mu_online_login.world_server values ('your_new_server_id', 'world');`
2. You need to add row in server list:\
`insert into mu_online_login.server_list values`\
`('your_new_server_id', 'your_new_server_id', 'name', 'port', 'ip', 'display_in_client_?', 0, 'default_world_of_this_server', 'x', 'y', 'server_type');`
3. For dummies:\
_ip_ localhost ip '127.0.0.1'\
_display_in_client_?_ is 0 or 1\
_default_world_of_this_server_ no need to set mostly, coz you always will be going to specified world\
_x_ and _y_ simply 75\
_server_type_ is
> SERVER_TYPE_PVP = 0,\
> SERVER_TYPE_NO_PVP = 1,\
> SERVER_TYPE_GOLDEN_PVP = 2,\
> SERVER_TYPE_GOLDEN_NO_PVP = 3

PS: table `mu_online_login.world_server` no need any rows if you have 1 server

# Step 2: .exe
So just copy GameServer.exe to GameServer_CastleSiege.exe

# Step 3: .config
1. Just copy gameserver.conf to gameserver_castlesiege.conf
2. Change GameServer.Code = your_new_server_id
3. Change GameServer.ServerType = server_type
> SERVER_TYPE_NORMAL = 0,\
> SERVER_TYPE_CASTLE_SIEGE = 1,\
> SERVER_TYPE_EVENT = 2,\
> SERVER_TYPE_ARKA_WAR = 3
4. Optional you can change ConsoleTitle

# Step 4: client
If your server is a sub-server, edit serverlist.bmd