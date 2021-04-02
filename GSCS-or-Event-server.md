# Step 1: add in db
So you need to add to 2 tables data:
1. You need to add for each world that would be on this server:
```sql
INSERT INTO mu_online_login.world_server VALUES ('your_new_server_id', 'world');
```
2. You need to add row in server list:
```sql
INSERT INTO mu_online_login.server_list VALUES
('your_new_server_id', 'your_new_server_id', 'name', 'port', 'ip', 'display_in_client_?', 0, 'default_world_of_this_server', 'x', 'y', 'server_type');
```
3. For dummies:\
_ip_ localhost ip '127.0.0.1'\
_display_in_client_?_ is 0 or 1\
_default_world_of_this_server_ no need to set, mostly, coz you always will be going to specified world\
_x_ and _y_ simply 75\
_server_type_ is:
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
If your server is a sub-server, edit serverlist.bmd.\
For event, cs, market and arkawar servers you dont need this.

# Step 5: monsters and NPC
To move all monsters from other server and make them exclusive for your new server:
```sql
UPDATE mu_online_game.monster SET `server` = 'your_new_server_id' WHERE 1 AND your_awesome_where_expression;
```

To copy monsters from one server to another (this is one query):
```sql
INSERT INTO mu_online_game.monster
SELECT `your_new_server_id`, `id`, `type`, `name`, `world`, `x1`, `y1`, `x2`, `y2`, `direction`, `spawn_delay`, `spawn_distance`,
`respawn_time_min`, `respawn_time_max`, `respawn_id`, `move_distance`, `npc_function`, `item_bag`, `script_name`, `elemental_attribute`, `disabled`, `quantity`
FROM mu_online_game.monster WHERE 1 AND your_awesome_where_expression;
```
your_awesome_where_expression - is like `type = 0 AND world = 1` to select needed rows to copy or update

# Step 6: server settings
To copy all settings from some server (this is one query):
```sql
INSERT INTO mu_online_game.settings
SELECT `your_new_server_id`, `key`, `value` FROM mu_online_game.settings WHERE `server` = 'server_id';
```