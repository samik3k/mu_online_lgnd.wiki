# Admin commands

## DB
Update mu_online_characters:
```sql
UPDATE mu_online_characters.character_info SET `admin_flags` = '4194303', `authority` = '2'
WHERE `char_id` = 'your_character_id';
```

## Commands
<details>
<summary>Reload</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| shop | .reload shop | |
| quest | .reload quest | |
| event | .reload event  #eventid | |
| monster | .reload monster #type | |
| config | .reload config | |
| item | .reload item | |
| character | .reload character | |
| skill | .reload skill | |
| teleport | .reload teleport | |
| cashshop | .reload cashshop | |
| mix | .reload mix | |
| world | .reload world | |
| pentagram | .reload pentagram | |

</p>
</details>
<details>
<summary>Item</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| normal | .item normal #count #type #index #lvl #dur #skill #luck #opt #exe #anc | |
| add | .item add #count #type #index #lvl #dur #skill #luck #opt #exe #anc | |
| show | .item show | |
| hide | .item hide #count #type #index #lvl #dur #skill #luck #opt #duration #looting | |
| remove | .item remove #owner | |
| pentagram | .item pentagram #type #index #level #sock1 #sock2 #sock3 #sock4 #sock5 #sockbonus | |
| gremory | .item gremory #count #type #index #lvl #dur #skill #luck #opt #exe #anc | |
| wing | .item wing #index #lvl #skc1 #skc2 #skc3 #skc4 #skc5 #skcb | |

</p>
</details>
<details>
<summary>Buff</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| up | .buff up #id #duration(min) #value | |
| all | .buff all #id #duration(min) #value | |
| to | .buff to #id #duration(min) #value | |

</p>
</details>
<details>
<summary>Monster</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| add | .monster add #id #spawn_distance #move_distance | |
| temp | .monster temp #monster #move_distance #despawn_time #despawn_die | |
| remove | .monster remove #guid | |
| alter | .monster alter #type #data | |

</p>
</details>
<details>
<summary>Ban</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| char | .ban char &lt;name> | |
| acc | .ban acc &lt;account> | |

</p>
</details>
<details>
<summary>Talk</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| guild | .talk guild &lt;guild> | |
| alliance | .talk alliance &lt;guild> | |

</p>
</details>
<details>
<summary>Zen</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| add | .zen add #ammount #type | |
| set | .zen set #ammount #type | |

</p>
</details>
<details>
<summary>Misc</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| kill | .misc kill &lt;name> | |

</p>
</details>
<details>
<summary>Change</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| guild | .change guild &lt;name> #guild | |
| alliance | .change alliance #guild #alliance | |
| hostil | .change hostil #guild #hostil | |
| csowner | .change csowner #owner | |
| crywolf | .change crywolf #state | |

</p>
</details>
<details>
<summary>Skill</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| add | .skill add #skill_id | |
| remove | .skill remove #skill_id | |

</p>
</details>
<details>
<summary>CastleSiege</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| reg | .siege reg &lt;guild> | |
| unreg | .siege unreg &lt;guild> | |
| incmark | .siege incmark &lt;guild> #count | |
| decmark | .siege decmark &lt;guild> #count | |
| kill | .siege kill &lt;name> #ammount | |
| npcload | .siege npcload | |
| fix | .siege fix | |
| fixgate | .siege fixgate #id | |

</p>
</details>
<details>
<summary>Stat</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| add | .stat add &lt;name> #stat_id #value | |
| set | .stat set &lt;name> #stat_id #value | |
| remove | .stat remove &lt;name> #stat_id #value | |

</p>
</details>
<details>
<summary>ArkaWar</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| regmaster | .arcawar regmaster &lt;guild> | |
| regmember | .arcawar regmember &lt;member> | |
| regsign | .arcawar regsign &lt;guild> #count | |
| reload | .arcawar reload | |

</p>
</details>
<details>
<summary>Quest</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| state | .quest state &lt;name> #id #state | |
| killcount | .quest killcount &lt;name> #id #slot #count | |

</p>
</details>
<details>
<summary>Other commands</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| kick | .kick &lt;name> #time(min) | |
| event | .event #id #invasion #time #notify_time | |
| stopevent | .stopevent #id #invasion | |
| mute | .mute &lt;name> #time | |
| restrict | .restrict &lt;player> #restriction #time | |
| online | .online | |
| shutdown | .shutdown #time(sec) | |
| action | .action #id | |
| firework | .firework | |
| challenge | .challenge #size | |
| setpk | .setpk &lt;name> #pk_level | |
| clear | .clear | |
| summon | .summon #id #move #time #type | |
| season | .season #id | |
| duelreset | .duelreset #room | |
| transfer | .transfer #server_id | |
| closeps | .closeps &lt;name> #operation | |
| postreset | .postreset | |
| globalmute | .globalmute | |
| macmute | .macmute &lt;name> #operation | |
| macrestrict | .macrestrict &lt;name> #operation #restriction #time | |
| iteminfo | .iteminfo #type #slot/#id> | |
| acckick | .acckick #account_id | |
| ipget | .ipget #account_id | |
| ipkick | .ipkick #account_id | |
| trace | .trace &lt;name> | |
| trans | .trans &lt;name> | |
| gate| .gate &lt;name> #gate | |
| move | .move &lt;name> #world #x #y | |
| follow | .follow #id | |
| updatestat | .updatestat &lt;name> | |
| active | .active 1/0 | |
| cmd | .cmd #type | |
| track | .track  | |
| spot | .spot #count | |
| attrchange | .attrchange #x #y #attr #apply | |

</p>
</details>

# Normal commands
<details>
<summary>Commands</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| addstr | /addstr #points | |
| addagi | /addagi #points | |
| addvit | /addvit #points | |
| addene | /addene #points | |
| addcmd | /addcmd #points | |
| hostilcancel | /hostilcancel | |
| request | /request &lt;status> | |
| postview | /postview #status | |
| refresh | /refresh | |
| addkick | /addkick &lt;name> | |
| removekick | /removekick &lt;name> | |
| kick | /kick &lt;name> | |
| guildwar | /guildwar &lt;guild> | |
| war | /war &lt;guild> | |
| battlesoccer | /battlesoccer &lt;guild> | |
| soccer | /soccer &lt;guild> | |
| post | /post &lt;message> | |
| csrefresh | /csrefresh | |
| master | /master | |
| offstore | /offstore | |
| auth | /auth | |
| offattack | /offattack | |
| pkpoints | /pkpoints | |
| gold | /gold | |
| errtel | /errtel #type #element #r1 #lv1 #r2 #lv2 #r3 #lv3 | |

</p>
</details>