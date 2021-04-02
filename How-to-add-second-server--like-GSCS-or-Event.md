# Step 1: add in db
So you need to add to 2 tables data:
1. You need to add (your_new_server_id, world), for each world that would be on this server:  
`insert into mu_online_login.world_server values ('your_new_server_id', 'world')`;
2. You need to add row in server list:  
`insert into mu_online_login.server_list values ('your_new_server_id', 'your_new_server_id', 'name', 'port', 'ip', 'display in client?', 0, 'default world_of_this_server', 'x', 'y', 0)`