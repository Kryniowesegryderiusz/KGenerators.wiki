# Introduction
KGenerators allows you to store data in a various database types. In case you want to migrate data between them you should use this tutorial.

# Converting databases in steps

1. For safety reasons you should make backup of all your KGenerators data
2. Open server console, as migrating data is only possible from there
3. Choose your new database type (YAML/MYSQL/SQLITE)
4. Type command `kgenerators convertdbto <database_type>`
5. Wait a while, migration will take place, database type in config.yml should be updated automatically

In case of any problem occured try to restart server and repeat previous steps. If issue still persists create `/kgen debug` link and contact us.

