We dont have filled DB.\
I made schemas and started to fill it. Many contributors from discord are filling now.\
Our DB dont have foreign keys for now and some primary keys are wrong.\
[My current DB](https://github.com/samik3k/mu_online_lgnd/tree/main/Database)\
Periodically i update dump when something work and maybe tested.

I dont use latest [@mesosa](https://github.com/DimensionGamers) commit from https://github.com/DimensionGamers/Lgd-Server

Mesosa upload some times DB parts, when we learn how to fill something and can compare with his\
You can check them in this [directory](https://github.com/DimensionGamers/Lgd-Server/tree/main/Databases/Game).

# Different table variants
So if you want to test my DB with latest original commit, you just need to drop tables\
monster, monster_template, quest_mu and rename (delete _orig form name) monster_orig, monster_template_orig, quest_mu_orig.

I hate when some table columns in CamelCase and other in snake_case.\
I "fixed" quest_mu to snake_case and ["fixed" source](https://github.com/samik3k/mu_online_lgnd/commit/4b65fbcc286a5c24cb5e9cc25d6794a7f54b88e6).

# My additions to DB
I added some new columns in tables:
* exp columns in monster_template
* quantity in monster
* scope_angel and delay in skill_special

Maybe i missed some additions, dont remember :D

# Databases info
* `mu_online_characters` => this for players data, items, skill, guild and other player stuff\
So, if you change something with player or run event, all data get in this DB.
* `mu_online_game` => this have probably full data folder from webzen server (mostly static)
* `mu_online_log` => all logs
* `mu_online_login` => accounts, security and serverlist data

# Queries
## Create account
```sql
INSERT INTO mu_online_login.accounts
(`account`, `password`, `email`, `security_code`, `register`, `golden_channel`, `secured`)
VALUES ('user2', SHA2(CONCAT("user2", ":", "123456"), 256), 'user2@email.com', '12digitsphra', NOW(), 1500434821, 1);
```

## Server signal
https://github.com/huesoamz/Lgd-Server/blob/main/Databases/server-signals-reloads-examples.sql  
You can add lines in `mu_online_game.server_signal` to ask server to do something,\
but it slow, faster to reload gameserver for now.\
Anyway didnt checked with admin commands.

## Copy table with data for test
```sql
CREATE TABLE table_test LIKE table_want_to_test;
INSERT INTO table_test
SELECT * FROM table_want_to_test;
```

# Data in DB
I didnt delete test account or test characters.\
Current test account: user 123456