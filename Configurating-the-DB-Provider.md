> Got stuck while configurating the DB-Settings? No worries, here I'll help you :)

First of all: What is a DB (or provider)?

IPGB comes with 3 DB-Providers
1. `SQLite` (Integrated Database, needs no configuration, yet not the most efficient)
2. `MySQL` (A remotely connected Database, you must own one and it's the most spread DB-Provider)
3. `CDB` (A MySQL-Based system developed by [SeaLife](https://github.com/SeaLife), only use this if you're already using it on your server)

> Setup Guide
1. `SQLite`: Select "SQLite" as DP-Provider, Save settings. That's it
2. `MySQL`: Install [MySQLOO v9.3](https://facepunch.com/showthread.php?t=1515853) (and the tmysql4 wrapper).

|Field|Explanation|Example|
|-----|-----------|------|
|IP|IP of the Server, the DB is running on|localhost or [AnyIP you can imagine]|
|Port|Port of the Server, the DB is running on |Default: 3306|
|Database|The Name of the Database|garrysmod or ipgb|
|User|Username which has access to the db |root|
|Password|Password of the Username which has access to the db|123 (Never do this.)|


3. `CDB`: Install SeaLife's [CDB Addon](https://github.com/SeaLife/CDB) and configurate it (`lua/database/sv_config.lua`)

|Field|Explanation|Example|
|-----|-----------|------|
|DB-Pool|The name of the DB Pool|gmod|

***

Still got any problems? [Create a ticket](https://scriptfodder.com/dashboard/support/tickets/create/3384), I'm happy to help you :)

