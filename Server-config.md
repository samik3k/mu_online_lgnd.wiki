Dont change ip in server configs.\
0.0.0.0 is listen servers on every ip on system.\
Dont change 127.0.0.1 in server configs, if only you have separate VPS or any other machine for each server.\
Need for connect gs to other servers.

# Server settings
So all settings stored in `mu_online_game.settings`.\
ServerId = -1 is default servers config.\
So if you need to add new setting to serverId = 2 just add new row in table:
```sql
INSERT INTO mu_online_game.settings VALUES ('serverId', 'key', 'value');
```

Full list of [settings](https://github.com/samik3k/mu_online_lgnd/wiki/Server-settings)

# DB
Just edit in all config files your DB creditionals.\
In files:
* _connectserver.conf_
* _game_common.conf_
* _loginserver.conf_
* _serverlink.conf_

When you install mysql it ask to set root password.\
Just open config files with notepad and change password to password you set.