# DB
Update mu_online_characters:
```sql
UPDATE mu_online_characters.character_info SET `admin_flags` = '4194303', `authority` = '2'
WHERE `char_id` = 'your_character_id';
```

# Commands
<details>
<summary>Reload</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| shop | | |
| quest | | |
| event | .event  #eventid | |
| monster | .monster #type | |
| config | | |
| item | | |
| character | | |
| skill | | |
| teleport | | |
| cashshop | | |
| mix | | |
| world | | |
| pentagram | | |

</p>
</details>
<details>
<summary>Item</summary>
<p>

| Command | Usage | Description |
| --- | --- | --- |
| normal | .item normal #count #type #index #lvl #dur #skill #luck #opt #exe #anc | |
| add | .item add #count #type #index #lvl #dur #skill #luck #opt #exe #anc | |
| show | | |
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