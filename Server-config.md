Dont change ip in server configs.\
0.0.0.0 is listen servers on every ip on system.\
Dont change 127.0.0.1 in server configs, if only you have separate VPS or any other machine for each server. Need for connect gs to other servers.

# Server variables
So all settings stored in game.settings.\
ServerId = -1 is default servers config.\
So if you need to add new setting to serverId = 2 just add new row in table:\
`insert into mu_online_game.settings values ('serverId', 'key', 'value');`\
I didnt add every setting some value, just that i need for now.

# DB
Just edit in all config files your DB creditionals.\
In files: connectserver.conf, game_common.conf, loginserver.conf, serverlink.conf\
When you install mysql it ask to set root password.\
Just open config files with notepad and change password to password you set.