# DB
Update mu_online_characters:
```sql
UPDATE mu_online_characters.character_info SET `admin_flags` = '4194303', `authority` = '2'
WHERE `char_id` = 'your_character_id';
```