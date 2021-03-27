We dont have filled DB.

I made schemas and started to fill db. Many contributors from discord are filling db now.

Our DB dont have foreign keys for now and some primary keys are wrong.

My current BD: https://github.com/samik3k/mu_online_lgnd/tree/main/Database

Periodically i update dump when something work and maybe tested.

I dont use latest memosa commit from https://github.com/DimensionGamers/Lgd-Server

So if you want to tets my DB, you just need to drop tables monster, monster_template, quest_mu and rename monster_orig, monster_template_orig, quest_mu_orig

I added some new columns in tables:
* exp columns in monster_template
* quantity in monster
* scope_angel and delay in skill_special

Maybe i missed some additions, dont remember :D