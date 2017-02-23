Requirements for running 2 servers.
2 Postgres databases on one database server with name Martin and Martin2 (optional you can choose own but then change it in code)
Code for both servers is same, only things which must be changed are (on second server):
1. change in bin/www file localhost port 8081
2. change databaseService.js database to Martin2
3. change cdnManagement.js port number to 8081
4. index.js change database to Martin2

Prepare 2 databases. Restore zaloha_db in pgAdmin 4 via restore on database.
Prepare records in cdn_interface table, offer status must be 4 (NotOffered) for creating offer.

All Done.